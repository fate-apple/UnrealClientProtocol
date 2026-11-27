---
name: unreal-modeling
description: 通过 GeometryScript + UCP 进行程序化网格建模。当用户要求创建、修改、修复、简化、UV、布尔、变形或以其他方式处理网格时使用。
---

# 网格建模

建模通过两条路径完成：**MeshOperationLibrary**（生命周期管理 + 类型桥接）和 **GeometryScript 原生库**（通过 UCP 调用已反射的函数）。

**前置条件**：UE 编辑器运行中，UCP 插件已启用。传输层见 [UCP 入口](../unreal-client-protocol/SKILL.md)。

## MeshOperationLibrary

CDO：`/Script/UnrealClientProtocolEditor.Default__MeshOperationLibrary`

### 生命周期

| 函数 | 参数 | 说明 |
|------|------|------|
| `CreateDynamicMesh` | — | 创建空的临时 DynamicMesh，返回对象路径 |
| `ReleaseDynamicMesh` | `Mesh` | 标记 mesh 等待 GC 回收 |

### 摘要

| 函数 | 参数 | 说明 |
|------|------|------|
| `GetMeshSummary` | `TargetMesh` | 返回 JSON：vertexCount、triangleCount、uvSetCount、bounds、hasNormals、hasVertexColors、hasMaterialIDs、hasPolygroups、isClosed、isDense |

### 资产读写

| 函数 | 参数 | 说明 |
|------|------|------|
| `CopyFromStaticMesh` | `TargetMesh`, `SourceStaticMesh` | 将 StaticMesh 加载到 DynamicMesh（默认选项） |
| `CopyToStaticMesh` | `SourceMesh`, `TargetStaticMesh` | 将 DynamicMesh 写回已有 StaticMesh |
| `CopyToNewStaticMeshAsset` | `SourceMesh`, `AssetPath` | 创建新 StaticMesh 资产，返回资产路径 |

### Selection 桥接

GeometryScript 的 `FGeometryScriptMeshSelection` 内部使用不可序列化的 `TSharedPtr` 存储数据，无法通过 JSON 传递。以下函数从普通输入创建 Selection。保留 Selection 和使用它的操作在同一引擎上下文。

| 函数 | 参数 | 说明 |
|------|------|------|
| `SelectAllTriangles` | `TargetMesh` | 选择全部三角形 |
| `SelectTrianglesByIDs` | `TargetMesh`, `TriangleIDs`(int 数组) | 按 ID 选择三角形 |
| `SelectVerticesByIDs` | `TargetMesh`, `VertexIDs`(int 数组) | 按 ID 选择顶点 |
| `SelectPolygroupByID` | `TargetMesh`, `PolygroupID`, `GroupLayer` | 按 Polygroup 选择 |
| `SelectMaterialByID` | `TargetMesh`, `MaterialID` | 按材质 ID 选择 |
| `GetSelectionIDs` | `Selection` | 从 Selection 提取 ID 数组 |

### 数据类型桥接

GeometryScript 的列表类型将元素保存在反射 JSON 不包含的原生存储中。在同一引擎上下文用 `Make*` 创建并使用，中间结果不可拆成两次 JSON 调用再传回。需要传出列表时，用 `Get*Array` 提取普通数组。

| Make 函数 | Get 函数 | 桥接类型 |
|-----------|----------|----------|
| `MakeIndexList(Indices, IndexType)` | `GetIndexListArray` | `FGeometryScriptIndexList` |
| `MakeVectorList(Vectors)` | `GetVectorListArray` | `FGeometryScriptVectorList` |
| `MakePolyPath(Points, bClosedLoop)` | `GetPolyPathArray` | `FGeometryScriptPolyPath` |
| `MakeSimplePolygon(Vertices)` | `GetSimplePolygonArray` | `FGeometryScriptSimplePolygon` |
| `MakeColorList(Colors)` | `GetColorListArray` | `FGeometryScriptColorList` |
| `MakeUVList(UVs)` | `GetUVListArray` | `FGeometryScriptUVList` |
| `MakeScalarList(Scalars)` | `GetScalarListArray` | `FGeometryScriptScalarList` |
| `MakeTriangleList(Triangles)` | `GetTriangleListArray` | `FGeometryScriptTriangleList` |

## 直接调用 GeometryScript

GeometryScript 函数是标准的 `BlueprintCallable` 静态函数，通过 UCP 通用 `call` + CDO 路径调用。

### CDO 路径格式

```
/Script/GeometryScriptingCore.Default__GeometryScriptLibrary_<类名>
```

示例：`/Script/GeometryScriptingCore.Default__GeometryScriptLibrary_MeshRepairFunctions`

### 参数规则

- **`UDynamicMesh*`**：传路径字符串，如 `"/Engine/Transient.DynamicMesh_0"`
- **`USTRUCT` Options**：传 JSON 对象，只写需要覆盖的字段，省略的字段使用默认值
- **`UENUM`**：传字符串，即枚举值名，如 `"Automatic"`、`"AttributeAware"`
- **`out` 参数**（如 `Outcome`、`NumFilledHoles`）：输入时省略，结果中自动返回
- **`Debug`**：省略（默认 nullptr）
- **World context**：省略经反射标为 `autoWorldContext` 的参数

### 返回值

多数 GeometryScript 函数返回 `UDynamicMesh*`（同一个对象，原地修改）。响应中包含 mesh 路径和所有 out 参数。

## 从模型读回到游戏镜头

1. 用 `CreateDynamicMesh` 建临时工作件。把返回的 UObject 路径传给 `CopyFromStaticMesh(TargetMesh, SourceStaticMesh)`，检查 `log` 并读回摘要。该复制调用在失败时也可能返回传入的网格。需要指定源模型或渲染 LOD 时，走[资产读写技能](../unreal-modeling-asset/SKILL.md)并记录实际读取的表示。
2. `GetMeshSummary` 提供包围盒、属性存在性和拓扑线索。其 `triangleCount` 来自 `GetNumTriangleIDs`，是三角形 ID 的上界。ID 有空洞时，直接在临时 DynamicMesh 上调用 `GetTriangleCount`。有法线、顶点色或材质 ID 的字段仍需检查其内容或分配。
3. 在已确认的写入范围内编辑、保存并重开，检查实际资产的几何、法线、UV、顶点色、材质与构建设置。便捷写回 `CopyToStaticMesh` 启用法线和切线重算。要保留原模型法线，核当前引擎的显式导入与写回选项，再检查读回内容。记录量到的是源模型还是渲染 LOD。启用 Nanite 时，回退网格面数只描述回退网格。
4. 检查游戏镜头时，固定场景、照明、相机和材质中无需改变的项。用正常游玩距离看轮廓和主次，用等尺度裁图和偏移镜检查台阶、厚度、接地以及遮挡。怀疑色层被读成地形时，比较同一形体在不同材色或无受光下的画面。确认最终的资产版本、组件变换和实际渲染方式。
5. 用 `ReleaseDynamicMesh(Mesh)` 释放本次使用的临时对象。

读取摘要的请求模板，`TargetMesh` 使用实际返回的路径。

```json
{"object":"/Script/UnrealClientProtocolEditor.Default__MeshOperationLibrary","function":"GetMeshSummary","params":{"TargetMesh":"<DynamicMeshObjectPath>"}}
```

## GeometryScript 库索引

每个库对应一个域 Skill，包含完整的函数签名、Options 结构体字段、枚举值和 JSON 示例：

| 域 Skill | 覆盖的库 |
|----------|----------|
| `unreal-modeling-primitives` | MeshPrimitiveFunctions、MeshModelingFunctions、PolyPathFunctions、SimplePolygonFunctions、PolygonListFunctions |
| `unreal-modeling-meshops` | MeshRepairFunctions、MeshSimplifyFunctions、RemeshingFunctions、MeshBooleanFunctions、MeshVoxelFunctions、MeshDecompositionFunctions、MeshBasicEditFunctions、MeshSubdivideFunctions、OpenSubdivFunctions |
| `unreal-modeling-uv` | MeshUVFunctions |
| `unreal-modeling-normals` | MeshNormalsFunctions |
| `unreal-modeling-deform` | MeshDeformFunctions、MeshTransformFunctions |
| `unreal-modeling-query` | MeshQueryFunctions、MeshSpatialFunctions、MeshSamplingFunctions、ContainmentFunctions、MeshComparisonFunctions、MeshGeodesicFunctions |
| `unreal-modeling-selection` | MeshSelectionFunctions |
| `unreal-modeling-attributes` | MeshVertexColorFunctions、MeshPolygroupFunctions、MeshMaterialFunctions |
| `unreal-modeling-asset` | StaticMeshFunctions、CreateNewAssetFunctions、CollisionFunctions、EditorDynamicMeshFunctions |

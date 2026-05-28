# 混凝土碳化 ANSYS 数值模拟

本目录提供两个 ANSYS APDL 脚本用于模拟混凝土碳化过程。

## 文件说明

| 文件 | 模型 | 难度 | 适用场景 |
|------|------|------|---------|
| `carbonation_2D_diffusion.mac` | 纯 Fick 扩散 | 入门 | 工程估算碳化深度,~~ √t 规律验证 |
| `carbonation_2D_reaction.mac`  | 扩散 + 反应耦合 (Papadakis 简化) | 进阶 | 研究 Ca(OH)2 消耗、碳化前沿移动 |

## 物理模型

控制方程 (二维瞬态):

```
∂C/∂t = D · ∇²C − k · C · [Ca(OH)₂]      (CO₂)
∂[Ca(OH)₂]/∂t = − k · C · [Ca(OH)₂]      (氢氧化钙)
```

| 符号 | 含义 | 默认值 | 单位 |
|------|------|--------|------|
| D | CO₂ 有效扩散系数 | 1.5×10⁻⁸ | m²/s |
| C_surf | 大气 CO₂ 浓度 | 7×10⁻⁴ | kg/m³ |
| [Ca(OH)₂]₀ | 初始 Ca(OH)₂ | 120 | mol/m³ |
| k | 反应速率常数 | 5×10⁻⁵ | m³/(mol·s) |

## 使用方法

### 方式 1: 图形界面
1. 启动 ANSYS APDL (Mechanical APDL Product Launcher)
2. 菜单 `File → Read Input from...` → 选择 `.mac` 文件
3. 等待求解完成,查看云图

### 方式 2: 命令行批处理
```bash
ansys232 -b -i carbonation_2D_diffusion.mac -o output.log
# 或更高版本
mapdl -b -i carbonation_2D_reaction.mac  -o output.log
```

### 输出
- `carbonation_profile.txt` — 沿深度方向 CO₂ 浓度数据
- `*.png` — 浓度场云图
- 终端打印估算的碳化深度 (mm)

## 参数标定建议

请用您的试验数据(快速碳化箱试验, 天然环境监测)拟合下列参数:

1. **D_CO2**: 与 w/c、RH、孔隙率强相关。Papadakis 经验式
   ```
   D = 1.64×10⁻⁶ · ε_p^1.8 · (1 − RH/100)^2.2     [m²/s]
   ```

2. **k**: 通常 1×10⁻⁵ ~ 1×10⁻⁴ 数量级,根据快速碳化 7d/14d/28d 深度反算。

3. **网格尺寸**: 建议 ≤ 2 mm,前沿区域加密。

4. **时间步**: 反应模型采用显式更新 [Ca(OH)₂],为保证稳定性
   `Δt < 1/(k·C_max)` ≈ 数小时量级。10 年模拟可分 200~500 步。

## 拓展方向

- 三维: PLANE55 → SOLID70 / SOLID90,几何用 BLOCK
- 含钢筋: 在保护层下添加 `钢筋区` 不参与扩散
- 湿度耦合: 双场分析,DOF=TEMP(CO₂) + 自定义场(RH)
- 严格耦合: 编写 USERMAT 或迁移到 Fluent (UDS + UDF)

## 参考文献

1. Papadakis V.G., Vayenas C.G., Fardis M.N. *A reaction engineering approach to the problem of concrete carbonation.* AIChE J., 1989.
2. Bary B., Sellier A. *Coupled moisture-carbon dioxide-calcium transfer model for carbonation of concrete.* Cem. Concr. Res., 2004.
3. 蒋利学 等. 《混凝土碳化深度的预测模型》. 工业建筑.

# Precipitation

## 1. 降雨估计的方法

降雨的估计策略取决于观测数据的类型，有三种观测类型

1. **点观测** (Point measurements)

   优点：可靠性高，使用历史悠久

   缺点：仪器误差，取样存在误差（降水具有空间异质性，有限的观测点无法完全代表整个区域）

2. **基于地面的雷达观测** (Ground-based radar measurements)

   优点：能够获得空间分布式降水数据，接近实时监测降水变化

   缺点：很难观测降雪。降水的物理相态需要提前判别

3. **基于卫星的观测** (Satellite-based measurements)

   优点：推测性的，实验性的，可全球覆盖

   缺点：时间采样较为稀疏，很难测量降雪

### 点观测

#### 雨量计的类型：

- 储存式雨量计 (Storage gages)
- 称重式自计雨量计 (Weighting-recording gages)
- 翻斗式雨量计 (Tipping-bucket gages)
- 光学雨量计 (Optical precipitation gages)
- 激光降水检测仪 (Laser Precipitation Monitor) (Disdrometer)

最常见及最大的误差来自**风的影响**。

#### 计算方法：

- Arithmetic-mean Method （算数平均值法）
- Thiessen Method （泰森多边形法）
- Isohyetal Method （等雨量线法）

计算复杂度：直接权重（根据雨量站数据分配权重） - 曲面拟合（建立连续空间降水分布） - 插值法

其中直接权重法属于确定性方法。

### 遥感数据 (Satellite Remote Sensing)

**云层信息获取基于两种图像：**

- Infrared (IR) 红外图像（云顶温度）  
- Visible (VIS) 可见光图像 （云层对太阳光的反射）

**其他估计降雨的方法：**大气模型预测

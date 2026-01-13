# GCP Picker - 历史地图地理配准工具

**零依赖、开箱即用** —— 一个极其简单的浏览器工具，只需点击地图、输入坐标，即可生成 GDAL 配准命令。

- 无需安装，双击 HTML 文件即可使用
- 无需学习 GIS 软件，纯鼠标操作
- 自动生成完整的 GDAL 命令，复制粘贴即可执行

## 背景

历史地图（如中国古代疆域图）通常没有地理坐标信息，无法直接在现代 GIS 系统或地球仪应用中使用。通过识别地图上的经纬度网格交点，我们可以建立像素坐标与地理坐标的对应关系，进而使用 GDAL 工具将图片转换为带有地理信息的 GeoTIFF 格式。

### 关于谭其骧《中国历史地图集》

本工具主要用于处理谭其骧主编的《中国历史地图集》扫描件。该地图集有以下特点需要注意：

- **投影方式**：采用正轴等积割圆锥投影（Albers 投影），而非简单的经纬度网格
- **变形特征**：高纬度地区（如东北、蒙古）存在明显的面积变形
- **控制点精度**：由于投影变形，使用经纬度网格交点作为控制点会有一定误差，配准结果为近似值
- **适用场景**：适合用于 Web 可视化展示，不适合精确的 GIS 分析

**工作流程：**
1. **控制点拾取** - 使用本工具在历史地图上点选经纬度网格交点
2. **坐标嵌入** - 使用 `gdal_translate` 将控制点信息写入图片
3. **坐标变换** - 使用 `gdalwarp` 将图片配准到 WGS84 坐标系
4. **格式转换** - 可选导出为 PNG 等格式用于 Web 显示

## 示例

本项目包含两幅中国历史地图的配准示例：

### 隋朝疆域图 (612 年)

| 原始图片 | 配准后 |
|---------|--------|
| ![隋朝原图](examples/sui_612.jpg) | ![隋朝配准](examples/sui_612_wgs84.png) |

### 唐朝疆域图 (669 年)

| 原始图片 | 配准后 |
|---------|--------|
| ![唐朝原图](examples/tang_669.jpg) | ![唐朝配准](examples/tang_669_wgs84.png) |

## 安装依赖

需要安装 GDAL 命令行工具：

```bash
# macOS
brew install gdal

# Ubuntu/Debian
sudo apt-get install gdal-bin

# Windows
# 下载 OSGeo4W 安装包: https://trac.osgeo.org/osgeo4w/
```

验证安装：

```bash
gdalinfo --version
# GDAL 3.x.x, released 20xx/xx/xx
```

## 使用方法

### 1. 启动控制点拾取工具

直接在浏览器中打开 `gcp_picker.html` 文件：

```bash
open gcp_picker.html          # macOS
xdg-open gcp_picker.html      # Linux
start gcp_picker.html         # Windows
```

### 2. 修改图片路径

编辑 `gcp_picker.html`，将 `<img>` 标签的 `src` 属性改为你的地图图片路径：

```html
<img id="image" src="your_map.jpg" onclick="addPoint(event)">
```

### 3. 拾取控制点

找到地图上的经纬度网格交点（如下图红圈标注处），点击该位置，在弹出框中输入对应的经度和纬度值：

![控制点拾取示例](examples/gcp_example.png)

**操作步骤：**
1. 在浏览器中打开工具，观察地图边缘的经纬度标注
2. 找到网格线的交点位置
3. 点击该交点，输入对应的经度（如 70）和纬度（如 50）
4. 重复此操作 6-8 次，覆盖地图的不同区域

**提示：** 选择分布均匀的控制点效果更好，尽量覆盖地图的四角和中心区域。

### 4. 执行 GDAL 命令

工具会自动生成以下格式的命令，复制到终端执行：

```bash
# 步骤 1: 添加控制点
gdal_translate -of GTiff \
  -gcp 100 200 75 45 \
  -gcp 500 200 115 45 \
  -gcp 100 600 75 25 \
  # ... 更多控制点
  your_map.jpg your_map_gcp.tif

# 步骤 2: 坐标变换到 WGS84
gdalwarp -t_srs EPSG:4326 -r bilinear -dstalpha your_map_gcp.tif your_map_wgs84.tif

# 步骤 3: 导出 PNG (可选)
gdal_translate -of PNG -outsize 50% 50% your_map_wgs84.tif your_map_wgs84.png

# 步骤 4: 验证结果
gdalinfo your_map_wgs84.tif | grep -E "Upper|Lower"
```

### 5. 验证结果

使用 `gdalinfo` 检查输出文件的地理范围：

```bash
$ gdalinfo sui_612_wgs84.tif | grep -E "Upper|Lower"
Upper Left  (  60.0,  55.0)
Lower Left  (  60.0,  10.0)
Upper Right ( 145.0,  55.0)
Lower Right ( 145.0,  10.0)
```

## GDAL 命令详解

### gdal_translate

将控制点信息写入图片：

```bash
gdal_translate -of GTiff \
  -gcp <像素X> <像素Y> <经度> <纬度> \
  input.jpg output_gcp.tif
```

- `-of GTiff`: 输出格式为 GeoTIFF
- `-gcp`: 定义一个控制点，格式为 `像素X 像素Y 经度 纬度`

### gdalwarp

根据控制点进行几何校正：

```bash
gdalwarp -t_srs EPSG:4326 -r bilinear -dstalpha input_gcp.tif output_wgs84.tif
```

- `-t_srs EPSG:4326`: 目标坐标系为 WGS84
- `-r bilinear`: 使用双线性插值重采样
- `-dstalpha`: 添加 Alpha 通道处理边缘透明

### 其他有用命令

```bash
# 查看图片信息
gdalinfo image.tif

# 转换格式
gdal_translate -of PNG input.tif output.png

# 缩放图片
gdal_translate -outsize 50% 50% input.tif output.tif

# 裁剪到指定范围
gdalwarp -te <xmin> <ymin> <xmax> <ymax> input.tif output.tif
```

## 文件结构

```
gcp-picker-gdal/
├── README.md              # 本文档
├── gcp_picker.html        # 控制点拾取工具
└── examples/              # 示例文件
    ├── gcp_example.png    # 控制点拾取示意图
    ├── sui_612.jpg        # 隋朝原图
    ├── sui_612_wgs84.png  # 隋朝配准后
    ├── tang_669.jpg       # 唐朝原图
    └── tang_669_wgs84.png # 唐朝配准后
```

## 参考资料

- [GDAL 官方文档](https://gdal.org/programs/)
- [gdal_translate 文档](https://gdal.org/programs/gdal_translate.html)
- [gdalwarp 文档](https://gdal.org/programs/gdalwarp.html)
- [GeoTIFF 格式说明](https://www.ogc.org/standards/geotiff)
- [谭其骧《中国历史地图集》](https://zh.wikipedia.org/wiki/中国历史地图集)

## License

MIT License

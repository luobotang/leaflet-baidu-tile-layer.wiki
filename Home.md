## 背景

LeafLet 是一个开源的 Web 地图组件，使用它可以在自己的网站页面展示地图。[LeafLet 官网](http://leafletjs.com/)的 demo 使用的是来自 OpenStreetMap 的数据：

```javascript
L.tileLayer('http://{s}.tile.osm.org/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="http://osm.org/copyright">OpenStreetMap</a> contributors'
}).addTo(map)
```

其中，url 里面的 x、y、z 会被替换为对应的瓦片（tile）图的坐标和层级。

那么百度地图的数据能不能接入到 LeafLet 上作为底图显示呢？

打开百度地图（http://map.baidu.com/），通过浏览器控制台监控网络访问，捕捉到很多地图加载瓦片图的请求，类似这样：

```
http://online1.map.bdimg.com/onlinelabel/?qt=tile&x=818&y=211&z=12&styles=pl&udt=20170112&scaler=1&p=0
```

稍加分析和验证，可以得出，url 参数中的 x、y、z 也是瓦片图的坐标和层级参数。不过，这些参数和 OpenStreetMap 数据的参数的含义是否一致呢？

查询了一些资料后，了解到 OpenStreetMap 与百度地图采用的是不同的瓦片切割与编码方式：

> [OpenStreetMap/Google/百度/Bing瓦片地图服务(TMS)](http://www.cnblogs.com/kekec/p/3159970.html)

然而，也有人尝试进行一些处理，使得能够接入百度地图数据，如 [sureleo/leaflet-baidu](https://github.com/sureleo/leaflet-baidu)。

## 目标

实现 LeafLet 接入百度地图的瓦片数据。

## 思路

我原想按照 leaflet-baidu 的模式，也进行坐标转换，直接由地图坐标和地图层级计算得到对应的瓦片图坐标（x,y,z）从而引用对应的 url 的图片。

按照上述思路实现的时候，坐标转换是个大问题。LeafLet 中预设了图像坐标系为 OpenStreetMap 那种原点在地图左上角，y 轴向下为正方向的情况，而百度地图的图像坐标系统何地图坐标系的坐标轴方向一致，转换起来很麻烦。leaflet-baidu 中进行了非常多的处理，目的就是进行坐标转换。

在经历了一些困难后，尽管初步实现了百度地图的展示，但是效果很差，而且要优化的话需要对 LeafLet 的架构进行全面的分析，从而替换所有涉及坐标转换的代码，不然总有地方会导致坐标计算出现问题。

后来我灵机一动，索性不去处理坐标轴方向的问题，也和 OpenStreetMap 那样，让 y 轴向下为正方向就好。只在最终的瓦片坐标（x,y,z）去获取对应的图片 url 时进行转换。这样坐标系还是类似的，地图展示应该不会出现大的问题，要修改的地方也不多。

## 实现

TODO
---
layout: post
title: "OpenCV 交互式 ROI 裁剪：用鼠标回调框出感兴趣区域"
date: 2026-12-29
categories: [opencv, python]
tags: [OpenCV, Python, 图像处理, 鼠标交互]
---

## 背景

做红绿灯颜色识别的小实验时，整张图里只有灯盘那一小块有用，其余都是背景。每次手动改坐标裁剪太麻烦，就写了一个几十行的交互式 ROI 工具：打开图片，鼠标拖一个矩形，松手就把框里的区域裁出来。

## 核心：三个鼠标事件

`cv2.setMouseCallback` 注册回调后，回调函数会收到事件类型和当前坐标。整个交互只用三个事件：

```python
def on_mouse(event, x, y, flags, param):
    global img, point1, point2, cut_img
    img2 = img.copy()
    if event == cv2.EVENT_LBUTTONDOWN:
        point1 = (x, y)
        cv2.circle(img2, point1, 10, (0, 255, 0), 5)
        cv2.imshow('image', img2)
    elif event == cv2.EVENT_MOUSEMOVE and (flags & cv2.EVENT_FLAG_LBUTTON):
        cv2.rectangle(img2, point1, (x, y), (255, 0, 0), 5)
        cv2.imshow('image', img2)
    elif event == cv2.EVENT_LBUTTONUP:
        point2 = (x, y)
        cv2.rectangle(img2, point1, point2, (0, 0, 255), 5)
        min_x = min(point1[0], point2[0])
        min_y = min(point1[1], point2[1])
        width = abs(point1[0] - point2[0])
        height = abs(point1[1] - point2[1])
        cut_img = img[min_y:min_y + height, min_x:min_x + width]
```

- **按下**：记下起点 `point1`，在图上画一个绿色圆点做标记；
- **拖动**：只有按住左键移动才画临时矩形（靠 `flags & cv2.EVENT_FLAG_LBUTTON` 判断），每帧从原图 `img.copy()` 重新画，避免矩形叠加残影；
- **松开**：记下终点，用红框定稿，然后用 numpy 切片裁出 `cut_img`。

主流程只有四行：`cv2.imread` 读图、`cv2.namedWindow` 建窗口、`cv2.setMouseCallback` 绑回调、`cv2.imshow` + `cv2.waitKey(0)` 阻塞等待。

## 当时踩到的两个细节

**切片方向不能搞反**。numpy 图像索引是 `img[y1:y2, x1:x2]`，先高后宽；而鼠标坐标是 `(x, y)`。如果直接写 `img[point1[1]:point2[1], point1[0]:point2[0]]`，从右下往左上拖时起止反了会得到空数组，所以要用 `min/abs` 算左上角坐标和宽高。

**`cv2.imshow` 必须在主线程循环里调**。在鼠标回调里频繁 `imshow` 在这个脚本里没问题，但如果放进多线程，Windows 下 OpenCV 窗口会直接崩。回调里只做数据更新、显示放主循环，是更稳的写法。

## 可以继续改的地方

- **保存结果**：现在 `cut_img` 只是内存里的数组，加一行 `cv2.imwrite('roi.png', cut_img)` 就能落盘；
- **支持多框**：用 `cv2.selectROI` 可以一行拿到 `(x, y, w, h)`，比自己写回调省事，而且能连续框多个区域；
- **参数化输入**：`img_path` 目前写死为 `eg.jpg`，改成 `sys.argv[1]` 就能复用；
- **交互体验**：拖动时实时显示矩形尺寸，松手后按 `s` 保存、`r` 重选、`q` 退出。

## 总结

`setMouseCallback` 是 OpenCV 里做交互标注最轻的方案，几十行就能做出框选 ROI 的小工具。关键是记住坐标顺序（x, y vs 行, 列）和从原图重绘防残影，剩下的都是锦上添花。

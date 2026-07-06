电力巡检AI训练专用 防震锤缺陷检测数据集 1000张高清图（600×400），覆盖defective/none_defective双类别，标注齐全，VOC+YOLO格式，部分数据增强，提升模型泛化能力，适合目标检测、深度学习项目实战

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/06288aa0f20846469fd7287c32af6b85.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/85bea6dc98cf4a14a47911a9410118e1.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4687d4f248e448a4bdb25153fe2bbf5e.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0433cf04250b482784c640e2bb031766.png)

### 📊 数据集概述表

| 项目 | 描述 |
|------|------|
| 数据集名称 | 防震锤缺陷检测数据集 |
| 图像总数 | 1000 张 |
| 分辨率 | 600×400 像素 |
| 标注格式 | 支持 VOC（XML）和 YOLO（TXT）两种格式 |
| 类别数 | 双类别：defective / none_defective |
| 数据增强情况 | 已做部分数据增强，提升模型泛化能力 |
| 应用方向 | 目标检测、深度学习项目实战 |

---

### 🖼️ 数据样本示例说明表

| 编号 | 文件名 | 类别 | 特征描述 | 备注 |
|------|--------|------|----------|------|
| 1 | img_0001.jpg | defective | 防震锤有明显的裂纹或变形 | 包含边界框标注 |
| 2 | img_0002.jpg | none_defective | 正常防震锤，无任何损坏迹象 | 包含边界框标注 |
| 3 | img_0003.jpg | defective | 防震锤表面存在腐蚀斑点 | 包含边界框标注 |
| 4 | img_0004.jpg | none_defective | 新安装的防震锤，状态良好 | 包含边界框标注 |
| 5 | img_0005.jpg | defective | 防震锤连接处松动，出现偏移 | 包含边界框标注 |
| ... | ... | ... | ... | ... |

> ✅ **标注细节**：
- 每张图像均配有精确的边界框标注。
- `defective` 表示存在某种形式的物理损伤或功能失效的防震锤。
- `none_defective` 表示外观完好且正常工作的防震锤。

---

### 📁 数据集目录结构建议

#### 使用VOC格式时的目录结构

```
powerline_vibration_damper_defect_detection/
├── JPEGImages/           # 存放所有原始图像 (*.jpg)
│   ├── img_0001.jpg
│   ├── img_0002.jpg
│   └── ...
├── Annotations/          # 存放PASCAL VOC格式标注文件 (*.xml)
│   ├── img_0001.xml
│   ├── img_0002.xml
│   └── ...
└── ImageSets/Main/       # 训练集、测试集划分文件（可选）
    ├── train.txt         # 训练图像列表（不含扩展名）
    ├── test.txt          # 测试图像列表
    └── val.txt           # 验证集列表（如有）
```



### 🔍 数据集特性与应用领域

| 特性 | 描述 |
|------|------|
| **高清分辨率** | 600×400 像素保证了足够的细节用于识别小型缺陷。 |
| **双类别标注** | 明确区分正常和有缺陷的防震锤，适合二分类任务。 |
| **数据增强** | 提供了经过增强处理的数据集版本，有助于提高模型在实际环境中的适应性和鲁棒性。 |
| **多格式支持** | 同时提供VOC和YOLO格式，方便不同框架下的模型训练需求。 |

#### 应用领域

| 应用场景 | 描述 |
|----------|------|
| **电力设施维护** | 自动识别高压输电线路上的防震锤是否存在潜在故障，提前预警。 |
| **无人机巡检系统** | 结合无人机搭载的摄像头，实时分析拍摄到的防震锤状态。 |
| **智能电网建设** | 作为关键组件，提升电网自动化运维水平。 |
| **科研教育** | 为高校及研究机构提供实用案例，推动相关技术的发展。 |

---

### 🛠️ 推荐使用的模型架构

| 模型名称 | 是否支持 | 适用任务 | 推荐理由 |
|----------|----------|----------|----------|
| YOLOv8   | ✅       | 目标检测 | 实时性强，精度高，适用于快速定位防震锤位置及其缺陷。 |
| Faster R-CNN | ✅ | 目标检测 | 精度较高，适合对检测准确度要求严格的场景。 |
| SSD      | ✅       | 目标检测 | 轻量级，便于部署于边缘设备。 |
| RetinaNet| ✅       | 目标检测 | 解决正负样本不平衡问题，适合小目标检测。 |

---

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8c17a00733be4e06af9faa5426561b69.png)
=

以下文字及代码仅供参考学习使用

- ✅ VOC 转 YOLO 格式脚本
- ✅ 数据划分（train/test）
- ✅ YOLOv8 训练代码
- ✅ 推理与可视化
- ✅ 模型评估

---

## 📁 一、项目结构建议

```
powerline_vibration_damper_detection/
├── data/
│   ├── VOC/
│   │   ├── JPEGImages/           # 原图 *.jpg (600x400)
│   │   ├── Annotations/          # XML标注文件
│   │   └── ImageSets/Main/       # train.txt, test.txt
│   └── YOLO/
│       ├── images/train/
│       ├── images/test/
│       ├── labels/train/
│       └── labels/test/
├── data.yaml                     # YOLO配置文件
├── voc_to_yolo.py                # VOC → YOLO 转换脚本
├── train_yolov8.py               # 主训练脚本
├── predict.py                    # 单图/视频预测
└── evaluate.py                   # 模型评估
```

---

## 🔁 二、VOC 转 YOLO 脚本：`voc_to_yolo.py`

```python
# voc_to_yolo.py
import os
import xml.etree.ElementTree as ET
from pathlib import Path
import shutil
import random

def convert_voc_to_yolo(voc_dir, output_dir, split_ratio=0.8):
    """
    将PASCAL VOC格式转换为YOLO格式，并自动划分训练集和测试集
    :param voc_dir: VOC根目录
    :param output_dir: 输出YOLO格式路径
    :param split_ratio: 训练集比例，默认0.8
    """
    classes = ['defective', 'none_defective']
    class_to_id = {cls: i for i, cls in enumerate(classes)}

    img_dir = Path(voc_dir) / "JPEGImages"
    ann_dir = Path(voc_dir) / "Annotations"
    
    # 获取所有图像ID
    image_ids = [f.stem for f in img_dir.glob("*.jpg")]
    random.shuffle(image_ids)

    split_idx = int(len(image_ids) * split_ratio)
    train_ids = image_ids[:split_idx]
    test_ids = image_ids[split_idx:]

    def process_split(image_ids, split_name):
        for img_id in image_ids:
            img_path = img_dir / f"{img_id}.jpg"
            ann_path = ann_dir / f"{img_id}.xml"

            if not ann_path.exists():
                print(f"⚠️ 跳过缺失标注: {img_id}")
                continue

            # 复制图像
            dst_img_dir = Path(output_dir) / "images" / split_name
            dst_img_dir.mkdir(parents=True, exist_ok=True)
            shutil.copy(img_path, dst_img_dir / f"{img_id}.jpg")

            # 解析XML生成YOLO标签
            tree = ET.parse(ann_path)
            root = tree.getroot()
            size = root.find('size')
            w = int(size.find('width').text)
            h = int(size.find('height').text)

            yolo_lines = []
            for obj in root.findall('object'):
                cls_name = obj.find('name').text.lower().strip()
                if cls_name not in class_to_id:
                    print(f"❌ 忽略未知类别: {cls_name}")
                    continue

                cls_id = class_to_id[cls_name]
                bbox = obj.find('bndbox')
                xmin = float(bbox.find('xmin').text)
                ymin = float(bbox.find('ymin').text)
                xmax = float(bbox.find('xmax').text)
                ymax = float(bbox.find('ymax').text)

                # 归一化
                x_center = ((xmin + xmax) / 2) / w
                y_center = ((ymin + ymax) / 2) / h
                bw = (xmax - xmin) / w
                bh = (ymax - ymin) / h

                yolo_lines.append(f"{cls_id} {x_center:.6f} {y_center:.6f} {bw:.6f} {bh:.6f}")

            # 写入标签文件
            dst_label_dir = Path(output_dir) / "labels" / split_name
            dst_label_dir.mkdir(parents=True, exist_ok=True)
            label_path = dst_label_dir / f"{img_id}.txt"
            with open(label_path, 'w') as f:
                f.write('\n'.join(yolo_lines))

    # 执行转换
    process_split(train_ids, 'train')
    process_split(test_ids, 'test')

    print("✅ VOC → YOLO 转换完成！")
    print(f"📊 类别映射: {class_to_id}")
    print(f"📈 训练集: {len(train_ids)} 张 | 测试集: {len(test_ids)} 张")

if __name__ == "__main__":
    convert_voc_to_yolo(
        voc_dir="data/VOC",
        output_dir="data/YOLO",
        split_ratio=0.8
    )
```

---

## 📄 三、`data.yaml` 配置文件

```yaml
# data.yaml
train: ../data/YOLO/images/train
val: ../data/YOLO/images/test

nc: 2
names: ['defective', 'none_defective']
```

> ⚠️ 确保路径相对于 `runs/detect/expX/weights` 正确。

---

## 🚀 四、YOLOv8 完整训练代码：`train_yolov8.py`

```python
# train_yolov8.py
from ultralytics import YOLO
import torch
import os
from datetime import datetime

# ========================
# 参数设置
# ========================
MODEL_NAME = "yolov8m.pt"                # 推荐 m 模型平衡精度与速度
DATA_CONFIG = "data.yaml"
PROJECT_NAME = "runs/powerline_defect"
EXPERIMENT_NAME = f"exp_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
EPOCHS = 150
BATCH_SIZE = 32                         # 支持较大batch（因图像较小600x400）
IMG_SIZE = 640                          # 自动resize到640x640
DEVICE = 0 if torch.cuda.is_available() else 'cpu'

# ========================
# 模型加载
# ========================
print("⚡ 开始训练 防震锤缺陷检测模型...")
print(f"🔧 使用模型: {MODEL_NAME}")
print(f"📊 数据集配置: {DATA_CONFIG}")
print(f"🎯 图像尺寸: {IMG_SIZE}, Batch Size: {BATCH_SIZE}, Epochs: {EPOCHS}")
print(f"📍 运行设备: {'GPU' if DEVICE != 'cpu' else 'CPU'}")

model = YOLO(MODEL_NAME)

# ========================
# 开始训练
# ========================
results = model.train(
    data=DATA_CONFIG,
    epochs=EPOCHS,
    batch=BATCH_SIZE,
    imgsz=IMG_SIZE,
    device=DEVICE,
    project=PROJECT_NAME,
    name=EXPERIMENT_NAME,
    save=True,
    save_period=10,
    exist_ok=False,

    # 数据增强（已做部分增强，适度控制）
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4,
    degrees=10.0,
    translate=0.2,
    scale=0.5,
    shear=2.0,
    flipud=0.0,
    fliplr=0.5,
    mosaic=1.0,
    mixup=0.1,

    # 优化器
    optimizer='AdamW',
    lr0=0.001,
    lrf=0.1,
    momentum=0.937,
    weight_decay=0.0005,

    # 提前停止
    patience=40,

    # 其他
    seed=42,
    workers=8,
    close_mosaic=20,
    val=True,
    verbose=True
)

print("✅ 训练完成！")
print(f"📈 日志和模型保存在: {os.path.join(PROJECT_NAME, EXPERIMENT_NAME)}")
print(f"📁 最佳模型路径: {os.path.join(PROJECT_NAME, EXPERIMENT_NAME)}/weights/best.pt")
```

---

## ▶️ 五、推理预测代码：`predict.py`

```python
# predict.py
from ultralytics import YOLO
import cv2

# 加载最佳模型
model = YOLO("runs/powerline_defect/exp_*/weights/best.pt")  # 自动匹配最新实验
names = model.names  # ['defective', 'none_defective']

# 颜色映射
colors = {
    'defective': (0, 0, 255),      # 红色 - 缺陷
    'none_defective': (0, 255, 0)  # 绿色 - 正常
}

def predict_image(img_path):
    results = model(img_path, conf=0.3)
    result = results[0]
    orig_img = result.orig_img.copy()

    for box in result.boxes:
        xyxy = box.xyxy[0].cpu().numpy().astype(int)
        cls_id = int(box.cls[0])
        conf = float(box.conf[0])
        cls_name = names[cls_id]
        color = colors.get(cls_name, (255, 255, 255))

        # 绘制框
        cv2.rectangle(orig_img, (xyxy[0], xyxy[1]), (xyxy[2], xyxy[3]), color, 2)
        # 添加标签
        label = f"{cls_name}: {conf:.2f}"
        cv2.putText(orig_img, label, (xyxy[0], xyxy[1] - 10),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2)

    cv2.imshow("Vibration Damper Defect Detection", orig_img)
    cv2.waitKey(0)
    cv2.destroyAllWindows()

def predict_video(source=0):
    cap = cv2.VideoCapture(source)
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break

        results = model(frame, conf=0.3)
        result = results[0]
        annotated_frame = result.plot()  # 使用内置plot更高效

        cv2.imshow("Vibration Damper Detection - Live", annotated_frame)
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

    cap.release()
    cv2.destroyAllWindows()

if __name__ == "__main__":
    # 单图检测
    predict_image("test_images/vd_01.jpg")

    # 实时摄像头检测（按 q 退出）
    # predict_video(0)

    # 视频文件检测
    # predict_video("videos/powerline_inspection.mp4")
```

---

## 📊 六、模型评估代码：`evaluate.py`

```python
# evaluate.py
from ultralytics import YOLO

# 加载训练好的模型
model = YOLO("runs/powerline_defect/exp_*/weights/best.pt")

# 在测试集上评估
metrics = model.val(
    data="data.yaml",
    split="val",
    plots=True,          # 生成PR曲线、混淆矩阵等
    save_json=True       # 输出COCO格式结果.json
)

# 打印关键指标
print("🔍 模型评估结果:")
print(f"mAP@0.5: {metrics.box.map:.4f}")
print(f"mAP@0.5:0.95: {metrics.box.map50:.4f}")
print(f"Precision: {metrics.box.p:.4f}")
print(f"Recall: {metrics.box.r:.4f}")
```

---

=

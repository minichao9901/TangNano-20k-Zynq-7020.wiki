# 第1步：转换图片
重点：！！默认进入的是v9的转换界面。我们要点击下面的v8的界面，进入v8的转换界面。
我没有注意到这个细节，在这个地方折腾了2个小时。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ce873f1a-b575-4773-b568-ae950973be7d)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/dd79e0ed-6839-4e94-a94e-5e3ca70bf866)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4cd0b5f1-d232-403c-9cc9-d56e2adcfcd1)

注意选择颜色的格式，要符合原子的rgb屏（lvgl用的是ARGB 32bits格式）

# 转换完后，点击文件打开看一下。
它会自动用vscode打开，确认ok。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/fee9597a-908a-4382-aae5-bd3bc27865df)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/fd1d4465-2d89-4805-b718-3ed18154130e)

# 拷贝文件，测试
将文件拷贝到工程下去，并在main.c中写如下程序进行测试
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b4757dec-4324-42aa-8ee4-b624cc7de9d5)

```c
LV_IMG_DECLARE(pic_1920x1080);

 void run_demo()
 {
     lv_obj_t *img = lv_img_create(lv_scr_act());
     lv_img_set_src(img, &pic_1920x1080);
}
```

# 结果
* 效果非常好。即使1920x1080的大图片，也可以在800x480的屏幕上显示。而且上下左右拖动图片的时候，可以显示更多的区域。效果相当于是在1920x1080的画布上，开了一个800x480的窗口，这个窗口是可以触摸滑动的。

# 补充
注意rgb565的屏，在转换的时候，需要选择如下格式
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/69964adc-2297-4713-b68d-2d53c7abb756)

这个文本里面实际上包含了rgb8, rgb565, rgb565_swap, rgb888等所有的情况。通过宏来选择不同的数据。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/cdde22b6-c132-4bf3-824b-d7d7d608b317)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9743bfe6-d9e9-4a98-bbb7-dbf599bf3097)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/92cdb035-5d5f-47d7-ab8f-5730a50589ce)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/dd9b452d-11c6-4d89-9c40-36888b4724b5)

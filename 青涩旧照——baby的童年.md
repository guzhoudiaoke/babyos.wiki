1. 那时我还是个引导扇区，工作在实模式，只能通过BIOS中断绘制一些文字
    * ![VGA文字模式](./images/0.bios_int10h_06h.png)
1. 后来我学会了使用VGA的图形模式，能够显示一些文字和绘制一些像素。那晚是平安夜，我祝大家圣诞快乐
    * ![VGA图形模式](./images/1.draw_pixels_by_write_video_ram_2.png)
1. 然后我学会了利用BIOS中断读取软盘扇区
    * ![读取软盘](./images/2.read_one_sect.png)
1. 我切换到了800x600 256色显示模式，并尝试绘制了一条直线
    * ![高分辨率](./images/3.svga.png)
1. 我进入了保护模式，并将一些数据通过引导盘写入内存，然后显示了一个小篆字体的Logo
    * ![显示Logo](./images/4.show_logo.png)
1. 我学会了显示ASCII字符和汉字，并绘制了《笑傲江湖-东方不败》中那首诗。“尘事如潮人如水，只叹江湖几人回。”啊～
    * ![绘制文字](./images/5.display_string.png)
1. 我学会了在墙上画一些线和基本的图形
    * ![基本图形](./images/6.graphics_lib.png)
1. 我切换到了800x600 24bit颜色模式，利用前面实现的基本图形绘制函数，绘制了一个和我妈妈linux一模一样的窗口
    * ![绘制窗口](./images/7.basic_gui.png)
1. 我学会了绘制bitmap，并且把关闭、最大最小化按钮画在了窗口上
    * ![绘制位图](./images/8.draw_bitmap.png)
1. 我学会了利用IO端口读硬盘扇区，但没有文件的概念。然后读取并绘制了和妈妈一模一样的桌面背景，并画了一个宝宝、一个美女在窗口上
    * ![读取硬盘扇区](./images/9.cmp_babyos_linux.png)
1. 我重新设置了GDT和IDT，并将IDT各项都指向一个默认处理函数，该处理函数对任何中断都只显示“未知的中断”
    * ![未知的中断](./images/10.unknown_int.png)
1. 我重新设置了前32号中断，并能够打印异常信息
    * ![除0错误](./images/11.divide_0.png)
# func_800307D8
95.79%匹配度原代码,唯一的问题就是addiu被填在jal之前，没有填在延迟槽里。
```c
extern int func_8003D668(char[]);
extern void func_8003D900(int);
extern void func_8003D920(int, int);

extern char D_80011268[16]="VSync: timeout\n";
extern volatile int D_80047D04;

void func_800307D8(int target, int timeout_shift)
{
    volatile int timeout_storage;

    timeout_storage = timeout_shift << 15;

    while (D_80047D04 < target) {
        --timeout_storage;

        if (timeout_storage == -1) {
            func_8003D668(D_80011268);
            func_8003D900(0);
            func_8003D920(3, 0);
            return;
        }
    }
}
```
优化后
```c
extern void JumpToBiosB0_Puts_d668(const char *message);
extern void ChangeClearPAD(int value);
extern void ChangeClearRCnt(int counter, int value);

// 原名：dword_80047D04
extern volatile int g_vsync_count;

// 原名：aVsyncTimeout
extern const char g_vsync_timeout_message[16]="VSync: timeout\n";

// VSync 延时等待超时后，清除手柄 PAD 和根计数器 RCnt 中断
void DelayAndClearPadAndRCntIrq_07d8(int target, int timeout_shift) {
    volatile int timeout = timeout_shift << 15;

    while (g_vsync_count < target)
    {
        --timeout;

        if (timeout == -1) {
            JumpToBiosB0_Puts_d668(g_vsync_timeout_message);
            ChangeClearPAD(0);
            ChangeClearRCnt(3, 0);
            return;
        }
    }
}
```

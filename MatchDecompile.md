# func_800307D8
94.21%匹配度原代码
```c
extern void func_8003D668(int *);
extern void func_8003D900(int);
extern void func_8003D920(int, int);

extern int D_80011268;
extern int D_80047D04;

void func_800307D8(int target, int timeout_shift) {
    volatile int timeout_storage = timeout_shift << 15;

    if (D_80047D04 >= target) {
        return;
    }

    for (;;) {
        timeout_storage = timeout_storage - 1;

        if (timeout_storage == -1) {
            func_8003D668(&D_80011268);
            func_8003D900(0);
            func_8003D920(3, 0);
            return;
        }

        if (D_80047D04 >= target) {
            return;
        }
    }
}
```
进一步修改
```c
extern void JumpToBiosB0_Puts_d668(const char *message);
extern void ChangeClearPAD(int value);
extern void ChangeClearRCnt(int counter, int value);

// 原名：dword_80047D04
extern volatile int g_vsync_count;

// 原名：aVsyncTimeout
extern const char g_vsync_timeout_message[];// "VSync: timeout\n"

// VSync 延时等待超时后，清除手柄 PAD 和根计数器 RCnt 中断
void DelayAndClearPadIrq_07d8(int target, int timeout_shift) {
    volatile int timeout = timeout_shift << 15;

    if (g_vsync_count >= target) {
        return;
    }

    for (;;) {
        timeout = timeout - 1;

        if (timeout == -1) {
            JumpToBiosB0_Puts_d668(g_vsync_timeout_message);
            ChangeClearPAD(0);
            ChangeClearRCnt(3, 0);
            return;
        }

        if (g_vsync_count >= target) {
            return;
        }
    }
}
```
再简化
```c
extern void JumpToBiosB0_Puts_d668(const char *message);
extern void ChangeClearPAD(int value);
extern void ChangeClearRCnt(int counter, int value);

// 原名：dword_80047D04
extern volatile int g_vsync_count;

// 原名：aVsyncTimeout
extern const char g_vsync_timeout_message[]; // "VSync: timeout\n"

// VSync 延时等待超时后，清除手柄 PAD 和根计数器 RCnt 中断
void DelayAndClearPadIrq_07d8(int target, int timeout_shift) {
    volatile int timeout = timeout_shift << 15;

    if (g_vsync_count >= target) {
        return;
    }

    do {
        timeout = timeout - 1;

        if (timeout == -1) {
            JumpToBiosB0_Puts_d668(g_vsync_timeout_message);
            ChangeClearPAD(0);
            ChangeClearRCnt(3, 0);
            return;
        }
    } while (g_vsync_count < target);
}
```

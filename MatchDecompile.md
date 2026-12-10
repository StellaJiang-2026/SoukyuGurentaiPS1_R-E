# void DelayAndClearPadAndRCntIrq_07d8(int target, int timeout_shift)
95%匹配度原代码,仅有一条指令的顺序有问题，lui指令。
```c
extern void JumpToBiosB0_Puts_d668(const char *message);
extern void ChangeClearPAD(int value);
extern void ChangeClearRCnt(int counter, int value);

extern volatile int g_vsync_count;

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


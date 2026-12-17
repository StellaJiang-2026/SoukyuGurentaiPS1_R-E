# OLOGOG.BIN

```c
          FUN_8001d720(0,&DAT_80180000);
          FUN_8001d7b0(0x15,&DAT_80180000);
          FUN_8001d8ac(3,&DAT_801df000,&DAT_80180000);
          LoadFileFromCD("\\TITLE\\OVERLOGO\\OLOGOA.BIN;1",&DAT_80180000);
          LoadFileFromCD("\\TITLE\\OVERLOGO\\OLOGOG.BIN;1",&g_GlobalBinBuffer_80155060);
          FUN_8001cdf0(&g_GlobalBinBuffer_80155060,0);//夹在两个LoadFileFromCD之间，所以g_GlobalBinBuffer必须在cdf0消费
          DAT_8004dfdc = 1;
          LoadFileFromCD("\\BIN\\TITSEC.BIN;1",&g_GlobalBinBuffer_80155060);
          DAT_8004e274 = 0;
          iVar6 = FUN_8001bc70(&DAT_801562a4,8);
          iVar5 = DAT_8004e200;
          *(undefined4 *)(iVar6 + 900) = 1;
```
 FUN_8001cdf0(&g_GlobalBinBuffer_80155060,0);//夹在两个LoadFileFromCD之间，所以g_GlobalBinBuffer必须在cdf0消费

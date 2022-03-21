```cpp
struct MAP_DATA
{
  BYTE U;
  BYTE V;
  BYTE W;
  BYTE H;
  __int16 C_pos_x;
  __int16 C_pos_y;
  __int16 B_pos_x;
  __int16 B_pos_y;
  BYTE Map_flg;
  BYTE Change_flag;
  BYTE Pl0_flg;
  BYTE Pl1_flg;
};

struct MAP_STAGE_INFO
{
  MAP_DATA *pMap_data;
  BYTE Room_num;
  char Map;
  WORD File_no;
};
```

```
Address      Data
0x53EAF8     Map_info0
0x53EB98     Map_info1
```
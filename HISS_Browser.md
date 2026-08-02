# HISS Browser

Browser 按 Header/Tile 目录打开 HISS，不应加载整文件。按视野读取所需 Tile 和子块，可显示 signal、support、SNR、元数据、无数据区域、坐标和数值查询。未知必需字段拒绝，未知可选字段跳过；不得猜测缺失的 tile_nside 等必需参数。

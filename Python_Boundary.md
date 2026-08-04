# Python边界

生产代码禁止Python编排器、DLL wrapper、pipeline adapter、子模块CLI、正式HISS Writer和Python替代C++科学算法。

仅允许`tools/astro_toolkit.py`、合成数据生成、测试驱动、日志分析和研究归档。可保留文件必须位于tools/tests/research，文件头含`NON_PRODUCTION_TOOL_ONLY`，且不被生产构建、安装包或编排器引用。

本轮不改Stage2算法，但旧Stage2 Python链不得作为生产入口，可移到research/archive并排除生产构建。

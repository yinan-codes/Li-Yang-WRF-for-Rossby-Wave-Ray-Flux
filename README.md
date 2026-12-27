# Li-Yang WRF
基于水平非均匀基本流场中的 Rossby 波射线追踪理论，Yang and Li（2025）提出了水平 Rossby 波射线通量（Wave Ray Flux，WRF）的概念，以下简称 Li–Yang WRF，用于诊断 Rossby 波的传播路径、局地波活动及传播方向。详细的理论框架及研究方法请参阅原文。

本套程序包括三个函数（Fun1_threshold、Fun2_region_threshold、Fun3_WRF_calculate）和一个主程序（WRF_universal），均以 .py 文件形式提供，各自的功能如下。
- Fun1_threshold：设置速度阈值，以剔除异常波数（可选）。
- Fun2_region_threshold：筛选经过指定目标区域的波射线。
- Fun3_WRF_calculate：计算波射线通量（Li–Yang WRF）。
随着程序的不断完善，目前已能够计算更多诊断变量，包括 Rossby 波的平均传播时间、平均传播速度以及经过指定目标区域的波射线源地位置等。这些变量同样为研究 Rossby 波活动提供了有力的诊断工具。

上述所有计算流程均由主程序（WRF_universal）统一调用和执行。
具体使用介绍在Python Li-Yang Wave Ray Flux Program Description–v4_Chinese.docx

## English version
Based on the Rossby wave ray tracing theory in horizontally nonuniform basic flows, Yang and Li (2025) introduced the concept of the horizontal Rossby wave ray flux (WRF), hereafter referred to as the Li–Yang WRF, which is developed to diagnose the propagation pathways, local activity, and propagation directions of Rossby waves. For a comprehensive account of the theoretical framework and methodological details, the reader is referred to the original publication.

The computational package comprises three functions (Fun1_threshold, Fun2_region_threshold, Fun3_WRF_calculate) and a main script (WRF_universal), all provided as .py files, with the following functionalities:

Fun1_threshold defines a velocity threshold to exclude anomalous wave numbers (optional);

Fun2_region_threshold identifies wave rays that pass through a specified target region;

Fun3_WRF_calculate evaluates the wave ray flux (Li–Yang WRF).With the continuous development of the program, an increasing number of diagnostic variables can be computed, such as the mean propagation time and velocity of Rossby waves, as well as the source locations of wave rays passing through it. These variables likewise serve as powerful diagnostic tools for investigating Rossby wave activity.

All procedures are implemented within the main script (WRF_universal).
For detailed usage instructions, please refer to Python Li-Yang Wave Ray Flux Program Description–v4_English.docx.

References
Yang, Y. N., and J. P. Li*, 2025: Novel monsoon indices based on vector projection and directed angle for measuring the East Asian summer monsoon. Clim. Dyn., 63, 210. https://doi.org/10.1007/s00382-025-07696-7

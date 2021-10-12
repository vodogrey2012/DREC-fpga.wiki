| # | Слайды                                                 | Код с лекции | Видео        | Литература | Задания |
|:-:| -----------------------------------------------------  |:------------:|:-------------:| ---- | ---- |
| 1 | [Введение. Логические элементы, критические пути. Маршрут проектирования цифровых ИС.](https://github.com/vodogrey2012/DREC-fpga/blob/main/slides/01.pdf) |  | [Запись](https://drive.google.com/file/d/1H3bsIv5wFaj1dNIhaBT2E6w-91Rp38dN/view?usp=sharing)  | [Верилог](https://github.com/vodogrey2012/DREC-fpga/blob/main/docs/VerilogLessons.pdf) |  [Критический путь](https://github.com/vodogrey2012/DREC-fpga/blob/main/problems/01/1.pdf) |
| 2 | [Интерфейсы (7seg, spi, uart, AMBA APB), verilog, обзор используемых САПР.](https://github.com/vodogrey2012/DREC-fpga/blob/main/slides/02.pdf) | [Делитель частоты](https://github.com/vodogrey2012/DREC-fpga/tree/main/lecture%20code/02) |[Запись](https://drive.google.com/file/d/10lY6iIXmqodloOo94f-tdYQK5jefMzCJ/view?usp=sharing) | [Стандарт](https://www.eg.bucknell.edu/~csci320/2016-fall/wp-content/uploads/2015/08/verilog-std-1364-2005.pdf) [Инструкция 1](https://github.com/viktor-prutyanov/drec-fpga-intro/wiki/Icarus-Verilog-and-GTKWave#icarus-verilog-и-gtkwave) [Инструкция 2](https://github.com/viktor-prutyanov/drec-fpga-intro/wiki/Quartus-18.1#quartus-181) [Инструкция 3](https://github.com/viktor-prutyanov/drec-fpga-intro/wiki/USB-Blaster) | [Свои триггеры](https://github.com/vodogrey2012/DREC-fpga/blob/main/problems/02/2.pdf) |
| 3 | [ JTAG, IP-блоки, quartus.](https://github.com/vodogrey2012/DREC-fpga/blob/main/slides/03.pdf) | [Проекты](https://github.com/vodogrey2012/DREC-fpga/tree/main/lecture%20code/03) | [Запись](https://drive.google.com/file/d/1Rk8HIGJ3upIYQibEE9XQk4GzlLgrh9UF/view?usp=sharing) | [Schematic](https://github.com/vodogrey2012/DREC-fpga/blob/main/docs/schematic_v200.pdf) | [Интерфейсы](https://github.com/vodogrey2012/DREC-fpga/blob/main/problems/03/3.pdf) |
| 4 | [Параметры синхросигналов, временные параметры триггеров, constraints.](https://github.com/vodogrey2012/DREC-fpga/blob/main/slides/04.pdf) | [Проект](https://github.com/vodogrey2012/DREC-fpga/tree/main/lecture%20code/04) | [Запись](https://drive.google.com/file/d/1_h4qSijLt0OhLvwqiABj8RzkMh714Hyk/view?usp=sharing) | [Constraints](https://www.intel.com/content/www/us/en/programmable/documentation/grc1529967026944.html), [sdc](https://www.intel.com/content/www/us/en/programmable/quartushelp/13.0/mergedProjects/tafs/tafs/tcl_pkg_sdc_ver_1.5.htm), [Design Guidelines](https://www.intel.co.jp/content/dam/www/programmable/us/en/pdfs/literature/an/an545.pdf)| [Constraints 1](https://github.com/vodogrey2012/DREC-fpga/blob/main/problems/04/4.pdf) |
| 5 | [Библиотека IP блоков, Flash, RAMs.](https://github.com/vodogrey2012/DREC-fpga/blob/main/slides/05.pdf) | [Проекты](https://github.com/vodogrey2012/DREC-fpga/tree/main/lecture%20code/05) | [Запись](https://drive.google.com/file/d/1WjMdnBSTKTwTkd7AFzIPLsPgyKHS8zvF/view?usp=sharing) | [Flash](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/an/an370.pdf), [M9K](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-iv/cyiv-51003.pdf), [SDRAM Spec](https://github.com/vodogrey2012/DREC-fpga/blob/main/docs/datasheet.pdf) | [FIFO](https://github.com/vodogrey2012/DREC-fpga/blob/main/problems/05/5.pdf) |
| 6 | [DDL, прямой и статистический методы внутреннего измерения синхросигналов. TDC.](https://github.com/vodogrey2012/DREC-fpga/blob/main/slides/06.pdf) |  |  | [Location](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/an/an578.pdf), [Habr](https://habr.com/ru/post/352276/comments/) |
| 7 | [Метастабильность триггеров, CDC.]() | |  |  |  |
| 8 | [Структурная схема PLL, DPLL.]() |  |  |  |  |
| 9 | [LFSR, TRNG.]() |  |  |  |  |
| 10| [Верификация: скановые цепи, ATPG, UVM.]() |  |  |  |  |

## Литература
* Основы языка проектирования цифровой аппаратуры Verilog / Соловьев В.В.
* Основы цифровой электроники / Ларин А.Л. — 2-е изд.
* Основы цифровой электроники / Токхейм Р.


## Руководства и спецификации

* [Altera Cyclone IV Device Handbook](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-iv/cyclone4-handbook.pdf)
* [Intel Quartus Prime Standard Edition User Guide: Design Recommendations](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug-qps-design-recommendations.pdf)

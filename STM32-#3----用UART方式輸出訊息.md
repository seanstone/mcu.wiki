UART是MCU輸出與輸入字串訊息最通用的方法。UART是**Universal Asynchronous Receiver/Transmitter**的縮寫，即**通用非同步收發傳輸器**。此範例的目標是從STM32 MCU輸出"Hello world!"字串輸出，透過NUCLEO-STM32F103開發板上ST-Link Debugger的USB to UART功能，轉換成USB訊號，顯示在電腦終端機(terminal)上。

UART是以一定時脈的串行高低電位，8位元為一組，加上可能的start bit/stop bit/parity bit，代表一字元。
![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/UART_timing_diagram.svg/1200px-UART_timing_diagram.svg.png)
常見的UART速率有9600, 115200 baud等，baud即每秒幾位元(bits/s)。最常見的模式是[8-N-1](https://en.wikipedia.org/wiki/8-N-1)，即(8) data bits, no (N) parity bit, and one (1) stop bit。

更多詳細資訊可見[成大資工Wiki -- UART](http://wiki.csie.ncku.edu.tw/embedded/USART)

#### 撰寫程式

#### 顯示"Hello world!"
pyserial 看 COM port
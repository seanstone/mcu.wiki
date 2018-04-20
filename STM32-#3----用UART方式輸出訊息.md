UART是MCU輸出與輸入字串訊息最通用的方法。UART是**Universal Asynchronous Receiver/Transmitter**的縮寫，即**通用非同步收發傳輸器**。此範例的目標是從STM32 MCU輸出"Hello world!"字串輸出，透過NUCLEO-STM32F103開發板上ST-Link Debugger的USB to UART功能，轉換成USB訊號，顯示在電腦終端機(terminal)上。

UART是以一定時脈的串行高低電位，8位元為一組，加上可能的start bit/stop bit/parity bit，代表一字元。
![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/UART_timing_diagram.svg/1200px-UART_timing_diagram.svg.png)
常見的UART速率有9600, 115200 baud等，baud即每秒幾位元(bits/s)。最常見的模式是[8-N-1](https://en.wikipedia.org/wiki/8-N-1)，即(8) data bits, no (N) parity bit, and one (1) stop bit。

更多詳細資訊可見[成大資工Wiki -- UART](http://wiki.csie.ncku.edu.tw/embedded/USART)

#### 撰寫程式

建立兩個檔案，並放在同個資料夾底下，此資料夾與libopencm3又處於同路徑，如：
* `libopencm3`
* `02-usart`
  * `usart.c`
  * `Makefile`

其檔案內容如下：

#### `usart.c`

```C
#include <libopencm3/stm32/rcc.h>
#include <libopencm3/stm32/gpio.h>
#include <libopencm3/stm32/usart.h>

int main (void)
{
    /* Enable peripheral clocks. */
    rcc_periph_clock_enable(RCC_GPIOA);
    rcc_periph_clock_enable(RCC_USART2);

    gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_2_MHZ, GPIO_CNF_OUTPUT_PUSHPULL, GPIO2);

    while (1)
    {
    }

    return 0;
}
```

寫成此程式主要需參考：
  * [**STM32F103xx Reference Manual**](http://www.st.com/resource/en/reference_manual/cd00171190.pdf)
  * [**libopencm3 API Documentation**](http://libopencm3.org/docs/latest/html/)

此程式所做的依序是:
  1. 令RCC(Reset & Clock Control)開啟GPIOA以及USART2的Clock。

  2. 設定GPIO PA5的模式為Push-pull輸出，最高速度2MHz。(參考[**STM32F103xx Reference Manual**](http://www.st.com/resource/en/reference_manual/cd00171190.pdf) p.170)
     ```
     gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_2_MHZ, GPIO_CNF_OUTPUT_PUSHPULL, GPIO5);
     ```

#### 顯示"Hello world!"
pyserial 看 COM port
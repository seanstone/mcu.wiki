在這個練習當中，我們要控制STM32F103 MCU，讓他從某一 GPIO 輸出高低變換的數位訊號，以使開發板上的LED閃爍。

首先，注意開發板上有一使用者可以控制的綠色LED，在MCU的右上方，標示為**LD2**：
<img src="img/ld2.png" width="300">
LD2是接到MCU的GPIOA5的腳位，這可以從[STM32 Nucleo-64 boards User manual (UM1724)](http://www.st.com/resource/en/user_manual/dm00105928.pdf)得知。在文件的第23頁寫著:
> User LD2: the green LED is a user LED connected to Arduino signal D13 corresponding to
> STM32 I/O PA5 (pin 21) or PB13 (pin 34) depending on the STM32 target. Refer to Table 11
> to Table 23 when:
>  • the I/O is HIGH value, the LED is on
>  • the I/O is LOW, the LED is off
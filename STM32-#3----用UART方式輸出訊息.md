UART是MCU輸出與輸入字串訊息最通用的方法。UART是**Universal Asynchronous Receiver/Transmitter**的縮寫，即**通用非同步收發傳輸器**。此範例的目標是從STM32 MCU輸出"Hello world!"字串輸出，透過NUCLEO-STM32F103開發板上ST-Link Debugger的USB to UART功能，轉換成USB訊號，顯示在電腦終端機（terminal)上。


#### pyserial 看COM port
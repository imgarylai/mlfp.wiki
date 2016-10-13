2016/10/13 
今天我跟左拔山、王子源到辦公室詢問了老師的 Feedback ，今天主要問的的是方向，跟之前討論過的一些比較模糊的細節

## 方向

教授看完報告後，認為我們的方向應該是沒問題的，他也給了我們一份 [Paper](http://stm.sciencemag.org/content/scitransmed/5/181/181ra50.full.pdf) 請大家下次開會前先看一下阿，**很重要**！

## Cox Model

這是之前寫信問但沒有回覆的問題，今天跟教授確認後，我們可以直接使用已經成熟的套件使用

## Feature Selection

**這部分我有點忘了...我盡量打出我記得的，看誰能幫我補充一下**

除了 Feature Selection 外，老師也有提到，因為我們的 feature 來自不同的東西組成，所以是否有些類別的 feature 可以直接不用，也可以當成討論的內容。
/**Ziyuan
*cooper还说mRna可以不用，因为这一部分包含比较多无关信息，但只是他think，具体还要我们测试。
*然后对于nan，删除feature可能比删除sample更好，因为可以保留更多的sample。
*还说5个人可以做蛮多的，至少每人一个。
*还有用likelihood做有监督学习训练更好，因为cindex范围【0，1】。
*/


## NaN 的處理

老師提出了一個統計學的作法來處理 NaN [Imputation](https://en.wikipedia.org/wiki/Imputation_(statistics))


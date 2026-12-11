# BlockChain：慈善捐款智能合約

用 Solidity 寫的慈善募款智能合約。任何人都能把 ETH 捐進合約，由發起人統一把款項轉給慈善機構，餘額公開可查。

## 合約內容（`CharityFundraising.sol`）

**建構時設定**：發起人名稱、慈善機構名稱、慈善機構錢包地址；部署者自動成為發起人，並記錄開始時間。

| 函式 | 誰能呼叫 | 功能 |
|---|---|---|
| `donate()` | 任何人（payable） | 捐款，依地址累計每位捐款人的金額與最後捐款時間 |
| `sendMoney()` | 只有發起人 | 把合約內全部餘額轉給慈善機構 |
| `constractBalance()` | 任何人 | 查詢合約目前的餘額 |
| `sponsors(address)` | 任何人 | 查詢某個地址的捐款紀錄 |

## 部署方式

合約使用 Solidity `>=0.5.12 <0.6.0`，最方便的方式是用 [Remix](https://remix.ethereum.org/)：

1. 新增檔案，貼上 `CharityFundraising.sol`
2. Compiler 選 0.5.x 版本並編譯
3. 在 Deploy 頁面填入發起人名稱、慈善機構名稱、慈善機構地址後部署
4. 用 `donate` 搭配 Value 欄位捐款，用 `sendMoney` 撥款

> 注意：`donate()` 的最低金額檢查是 `msg.value >= 1`，單位是 wei，不是註解寫的 1 ether。

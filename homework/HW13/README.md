# 第十三週習題：用 AI + minilib 學 Lean 證明

我用 **[claude]((https://claude.ai/share/d718e31c-cd0b-4281-a71d-248fe42c2b3e))**

這次作業是讀 issue #16 的參考資料，實際安裝 Lean、編譯 minilib，並用實驗確認「什麼叫證明完畢」。我把 Lean 4.36.0 裝好，clone `lean-minilib` 後執行 `lake build`，80 個工作全部通過（約 25 秒）。另外寫了 `Lab.lean` 與 `LabBad.lean` 兩個實驗檔，放在 lean-minilib 根目錄，用 `lake env lean ...` 就能重現下面的結果。

---

## 1. 環境與建置

- Lean 4.36.0（minilib 的 `lean-toolchain` 指定版本）
- `git clone https://github.com/ccc-lean/lean-minilib`
- `cd lean-minilib && lake build`

實際結果：

```
Build completed successfully (80 jobs)
```

大約 25 秒編譯完成。若要在自己的電腦重現，先照 <https://lean-lang.org/install/manual/> 安裝 elan，VS Code 再裝 Lean 4 擴充套件；打開 `Minilib/*.lean`，把游標停在證明裡，右邊的 Infoview 會顯示當下的目標（goal）。

---

## 2. Lean 在證明什麼？

核心觀念是 **命題就是型別，證明就是那個型別的值**，也就是 Curry–Howard 對應。

| 數學 | Lean |
|---|---|
| 命題 `p ∧ q → q ∧ p` | 一個型別 |
| 這個命題的證明 | 一個型別為 `p ∧ q → q ∧ p` 的值（函數） |
| 「若 p 則 q」 | 函數：給我 p 的證據，我還你 q 的證據 |
| 「p 且 q」 | 一對：（p 的證據, q 的證據） |
| 「存在 x 使 P x」 | 一對：（具體的 x, P x 的證據） |
| 「¬p」 | 函數 `p → False` |

例如 `Lab.lean` 裡的第一個實驗：

```lean
theorem my_and_swap (p q : Prop) : p ∧ q → q ∧ p :=
  fun h => ⟨h.right, h.left⟩
```

意思是：拿到 `h`（`p ∧ q` 的證據），把它拆開再反過來組成 `q ∧ p` 的證據。這個函數的型別和定理敘述對得上，所以它就是證明。

同一件事也可以用 tactic 寫：

```lean
theorem my_and_swap' (p q : Prop) : p ∧ q → q ∧ p := by
  intro h          -- 目標：q ∧ p，已知 h : p ∧ q
  constructor      -- 拆成兩個目標：q、p
  · exact h.right  -- 關掉 q
  · exact h.left   -- 關掉 p
```

tactic 其實是在幕後幫你組出那個值，最後 Lean 檢查的仍然是「這個值的型別對不對」。

---

## 3. minilib 的招牌證明：質數有無限多個

`Minilib/NumberTheory.lean:77`：

```lean
theorem exists_prime_gt (n : Nat) : ∃ p, n < p ∧ Prime p
```

敘述是：對任何 `n`，都有一個比 `n` 大的質數，也就是質數有無限多個。

證明思路就是歐幾里得的方法：

1. `n! + 1 ≥ 2`，所以它有一個質因數 `p`（引用前面的定理 `exists_prime_dvd`）。
2. 假設 `p ≤ n`，那麼 `p` 會整除 `n!`（引用定理 `dvd_fact`）。
3. `p` 同時整除 `n!` 和 `n! + 1`，所以 `p` 也整除 `1`。
4. 但質數一定 `≥ 2`，不可能整除 `1`，產生矛盾，所以 `p > n`。

`Prime` 的定義也寫得很清楚：

```lean
def Prime (p : Nat) : Prop := 2 ≤ p ∧ ∀ m, m ∣ p → m = 1 ∨ m = p
```

重點是：證明裡的每一步都只引用**之前已經被 Lean 檢查過的定理**，像疊積木一樣。minilib 的分層也是這樣：`Logic`（只有排中律一條公理）→ `Set`、`Algebra`、`NumberTheory` → `Real` → 微積分、幾何、機率……上層只使用下層證過的東西。

---

## 4. 為什麼那樣就算「證明完畢」？

### (a) Lean 的 kernel 做型別檢查

證明寫完後，Lean 的核心（kernel）會檢查「這個值的型別真的是定理敘述的那個型別」。kernel 很小、規則很少，所以可以信任。只要型別檢查通過，而且沒有剩下的目標，就是證完。

### (b) 沒有未解的目標

tactic 證明如果寫到一半，Lean 會說還有目標沒關掉；要到 **No goals** 才算完成。也就是說，不是「看起來差不多」就好，而是每一個目標都必須被消掉。

### (c) 沒有 `sorry`

`sorry` 可以讓檔案編譯過去，但這只是暫時跳過證明，Lean 會留下警告，而且公理稽核會抓到它。真正完成的證明不能依賴 `sorry`。

### (d) 公理稽核

`#print axioms` 會列出每個定理用到哪些公理。只要用到不在認可清單上的公理（尤其是 `sorryAx`），就不算證明完成。minilib 的 CI 會對每一個定理跑這個稽核（`scripts/AxiomAudit.lean`），出現 `sorry` 或未認可的公理就失敗。

所以「證明完畢」同時滿足這四點：

1. 編譯沒有 error（型別對得上）
2. 沒有未解的目標
3. 沒有 `sorry`
4. `#print axioms` 只出現認可的公理（minilib 總共只有 4 條：排中律、實數、有序域、完備性）

這四點都成立，這個定理就是「從那幾條公理出發，邏輯上一定成立」，而且是機器檢查過的，不是靠人眼看。

---

## 5. 好證明 vs 壞證明：我的實驗結果

我把實驗分成兩個檔案：`Lab.lean` 放正確的證明，`LabBad.lean` 故意放錯的證明。以下都是實際執行 `lake env lean` 的結果。

### (1) 證明寫錯：順序放反

```lean
theorem bad (p q : Prop) : p ∧ q → q ∧ p :=
  fun h => ⟨h.left, h.right⟩
```

Lean 直接回報：

```
error: Application type mismatch: The argument h.left
has type p but is expected to have type q
```

`h.left` 是 `p` 的證據，但 `q ∧ p` 的第一個位置需要 `q` 的證據，型別不合，所以被擋下來。

### (2) 證明寫一半：還有目標沒關

```lean
theorem half (p q : Prop) : p ∧ q → q ∧ p := by
  intro h
  constructor
  · exact h.right
```

Lean 回報：

```
error: unsolved goals
case right
p q : Prop
h : p ∧ q
⊢ p
```

還有 `⊢ p` 這個目標沒關掉，所以不算完成。**要看到「No goals」才是證完。**

### (3) 用 `sorry` 偷懶

```lean
theorem cheat : 1 = 2 := by sorry
```

這樣可以編譯，但會出現警告：

```
warning: declaration uses 'sorry'
```

再用 `#print axioms` 檢查，就會現形：

```
'my_and_swap' does not depend on any axioms
'Minilib.demorgan_and' depends on axioms: [em]
'Minilib.NumberTheory.exists_prime_gt' depends on axioms: [propext, em, Quot.sound]
'cheat' depends on axioms: [sorryAx]
```

- `my_and_swap` 完全不需要任何公理。
- 德摩根定律（合取版）需要排中律 `em`。
- 質數無限多用到 `em`，以及 Lean 內建的 `propext`、`Quot.sound`。
- `cheat` 依賴 `sorryAx`，所以它不是證明。

### (4) 實驗總結

| 情況 | Lean 的反應 | 算不算證完 |
|---|---|---|
| 正確的證明 | 編譯通過，No goals | 是 |
| `h.left` / `h.right` 放反 | `type mismatch` | 否 |
| tactic 沒寫完 | `unsolved goals` | 否 |
| 用 `sorry` | 編譯通過，但有警告，且依賴 `sorryAx` | 否 |
| 公理稽核不通過 | `#print axioms` 出現未認可公理 | 否 |

---

## 6. 用 AI 學 Lean 的心得

- 可以請 AI 解釋某一行 tactic 在做什麼，再到 Infoview 對照目標怎麼變，這比只看文件快很多。
- AI 寫的 Lean 證明不一定正確，但這其實沒關係：**丟給 Lean 編譯就知道**，Lean 是最終裁判。
- 這也是 Lean 和 AI 很搭的原因：AI 負責猜，Lean 負責驗。猜錯就看錯誤訊息，再修。
- 但最後還是要自己看懂「為什麼這樣寫型別會對」，不然只是把 AI 的答案貼上去，遇到下一個定理還是不會寫。

---

## 7. 執行方式

在 `lean-minilib` 根目錄放入 `Lab.lean` 與 `LabBad.lean` 後：

```bash
cd lean-minilib

lake build                 # 編譯整個 minilib，應該看到 80 jobs 全部成功
lake env lean Lab.lean     # 正確證明的實驗
lake env lean LabBad.lean  # 故意寫錯的證明，觀察錯誤與警告
```

`LabBad.lean` 會刻意編譯失敗，這是預期結果，用來觀察 Lean 如何擋下壞證明。

---

## 8. 結論

Lean 不是靠人眼判斷證明對不對，而是靠 kernel 做型別檢查。命題是型別，證明是那個型別的值；只要值組得出來、型別對得上、沒有未解目標、沒有 `sorry`、而且公理稽核只出現認可的公理，這個定理就算證完。這次把 minilib 的 80 個工作全部編譯通過，也實際看到錯誤證明、未完成證明和 `sorry` 分別被 Lean 用什麼方式擋下來，讓我比較清楚「證明完畢」在機器眼中到底是什麼意思。

---


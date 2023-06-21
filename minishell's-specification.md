## builtin command
### echo ([Issue #59](https://github.com/habvi/42_minishell/pull/59#issue-1727790466))
- option なし
- option あり
  - `-n` : `-n`, `-nnn`, `-n -n -n`
- 未対応
  - error 系(対応予定)

### env
- 引数あり: error
- stdout environ : `key=value\n`
- 未対応
  - exit status 126,127 の違い(対応検討)

### exit ([Issue #77](https://github.com/habvi/42_minishell/pull/77#issue-1730004526))
- 引数なし
- 引数あり : 個数や引数の種類によっては error
- 未対応
  - non-interactive mode 時の prompt,`exit` 出力 (対応検討)

### unset
- an invalid option (error all options)
- 未対応
  - a NAME is read-only

## 環境変数
  - 対応

  - 未対応
     - `$_`
  - mallocエラー
     - main終了時にenv->hashをfree 




## builtin command
### echo
- 対応
  - `-n` : `-n`, `-nnn`, `-n -n -n`
- 未対応

### env
- 対応
  - stdout 環境変数 : `key=value\n`
- 未対応
  - exit status 126,127 の違い(対応検討)

### exit
- 対応
- 未対応

### unset
- 対応
  - an invalid option (error all options)
- 未対応
  - a NAME is read-only

## 環境変数
  - 対応

  - 未対応
     - `$_`
  - mallocエラー
     - main終了時にenv->hashをfree 




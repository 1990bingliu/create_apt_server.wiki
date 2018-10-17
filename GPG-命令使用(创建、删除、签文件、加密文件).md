# GPG 命令使用
* 常看当前gpg秘钥列表 `gpg --list-key` or `gpg -k`
* 创建gpg秘钥 `gpg --gen-key`
* 导出公钥 `gpg -a --export <keyID> > key.pub`
* 删除gpg秘钥 `gpg --delete-key <keyID-1> [keyID-2] [keyID-3]`


https://m602dev.xii.jp/blog/tech/cse/pc-trouble/commands/network-reset/


DNSクリア
```
ipconfig /flushdns
```

IPアドレス引き直し
```
ipconfig /release
ipconfig /renew
```

ネットワークスタックリセット（要管理者権限・要再起動）
```
netsh winsock reset
netsh int ip reset
```

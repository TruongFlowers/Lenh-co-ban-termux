# Lenh co ban tren termux
1, Xoá lịch sử Termux
```
history -c && history -w && rm ~/.bash_history
```
2, Xoá cụ thể (gõ "history" để xem lịch sử)
```
history -d <số_thứ_tự>
```
3, auto xoá khi thoát (mỗi khi thoát hãy gõ "exit")
```
echo "rm ~/.bash_history" > ~/.bash_logout
```

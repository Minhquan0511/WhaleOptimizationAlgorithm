Chạy chương trình bằng cách gõ cmd:
python3 run.py

Trong file run.py đã được thiết lập sẵn một số hàm mục tiêu như matyas, eggholder, booth,.. (mặc định là booth), lựa chọn hàm bằng -func

Có thể  thiết lập số iteration bằng -ngens và số cá thể trong quần thể bằng -nsols

Có thể thiết lập thời gian update giữa các iteration bằng -t

Ví dụ:
python3 run.py -func matyas -ngens 30 -nsols 30 -t 1.0
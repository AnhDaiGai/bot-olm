# bot-olm
[botchaytudong.html](https://github.com/user-attachments/files/22247911/botchaytudong.html)<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>OLM AI Bot Web</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; background: #f7f7f7;}
        form { background: #fff; padding: 20px; border-radius: 8px; width: 400px; margin: auto;}
        input, button { width: 100%; margin: 8px 0; padding: 8px; }
        .result { background: #e3fbe3; padding: 15px; border-radius: 8px; margin: 20px auto; width: 400px;}
    </style>
    <script>
        function saveKey(event) {
            event.preventDefault();
            const key = document.getElementById('key-input').value;
            if (!key) {
                alert("Vui lòng nhập key!");
                return false;
            }
            localStorage.setItem('key', key);
            alert("Đã lưu key!");
            // Có thể thêm code chuyển trang hoặc đóng form nếu muốn
            return false; // Không submit form
        }
    </script>
</head>
<body>
    <h2>Bot AI Làm Bài Tập OLM.vn</h2>
    <form method="POST">
        <label>Tài khoản OLM:</label>
        <input type="text" name="olm_user" required>
        <label>Mật khẩu OLM:</label>
        <input type="password" name="olm_pass" required>
        <label>Link bài tập:</label>
        <input type="text" name="olm_link" required>
        <button type="submit">Bắt đầu làm bài!</button>
    </form>
    <!-- Form nhập key bắt buộc -->
    <form onsubmit="saveKey(event)" style="margin-top: 30px;">
        <label>Key:</label>
        <input type="text" id="key-input" name="key" placeholder="Nhập key của bạn" required>
        <button type="submit">Lưu key</button>
    </form>
    {% if result %}
        <div class="result">
            <b>Kết quả AI trả lời:</b>
            {% if result.error %}
                <div style="color:red;">Lỗi: {{ result.error }}</div>
            {% else %}
                <ul>
                {% for r in result %}
                    <li><b>Câu hỏi:</b> {{ r.question }}<br><b>Đáp án:</b> {{ r.answer }}</li>
                {% endfor %}
                </ul>
            {% endif %}
        </div>
    {% endif %}
</body>
</html>

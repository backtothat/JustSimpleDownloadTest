<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>파일 다운로드 테스트</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      background: #f5f5f5;
    }

    .box {
      background: white;
      padding: 40px;
      border-radius: 16px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.08);
      text-align: center;
    }

    h1 {
      margin-bottom: 12px;
    }

    p {
      color: #666;
      margin-bottom: 24px;
    }

    a.download-btn {
      display: inline-block;
      padding: 14px 24px;
      border-radius: 12px;
      text-decoration: none;
      background: #111;
      color: white;
      font-weight: bold;
    }

    a.download-btn:hover {
      opacity: 0.9;
    }
  </style>
</head>
<body>
  <div class="box">
    <h1>파일 다운로드 페이지</h1>
    <p>아래 버튼을 누르면 sample.txt 파일이 다운로드됩니다.</p>
    <a class="download-btn" href="sample.txt" download>파일 다운로드</a>
  </div>
</body>
</html>

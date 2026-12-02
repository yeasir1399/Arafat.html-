
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Student Profile</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #141e30, #243b55);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .profile-card {
            width: 350px;
            background: white;
            border-radius: 20px;
            overflow: hidden;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .header {
            background: linear-gradient(135deg, #00b09b, #96c93d);
            color: white;
            padding: 35px 20px;
        }

        .header h1 {
            font-size: 26px;
            margin-bottom: 8px;
        }

        .header p {
            font-size: 14px;
        }

        .profile-info {
            padding: 25px;
            text-align: left;
        }

        .info {
            padding: 12px;
            margin-bottom: 10px;
            background: #f1f5f9;
            border-radius: 10px;
            color: #243b55;
            font-size: 15px;
        }

        .info strong {
            color: #008f83;
        }

        .footer {
            background: #243b55;
            color: white;
            padding: 15px;
            font-size: 13px;
        }
    </style>
</head>

<body>

    <div class="profile-card">

        <div class="header">
            <h1>Yeasir Arafat</h1>
            <p>Student Profile</p>
        </div>

        <div class="profile-info">

            <div class="info">
                <strong>Name:</strong> Yeasir Arafat
            </div>

            <div class="info">
                <strong>Roll:</strong> 409
            </div>

            <div class="info">
                <strong>Form:</strong> Shimul
            </div>

            <div class="info">
                <strong>College:</strong>
                Rajshahi Cantonment Public School and College
            </div>

            <div class="info">
                <strong>Class:</strong> XI
            </div>

            <div class="info">
                <strong>House:</strong> Padma
            </div>

            <div class="info">
                <strong>Hobby:</strong> Music 🎵
            </div>

        </div>

        <div class="footer">
            © 2026 | My Personal Profile
        </div>

    </div>

</body>
</html>

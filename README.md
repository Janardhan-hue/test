
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>YourApp | Login</title>

  <!-- Font -->
  <link href="/Day3/styles.css" rel="">

  <style>
    * {
      box-sizing: border-box;
      font-family: 'Arimo', sans-serif;
    }

    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #f4f6f8;
    }

    .container {
      width: 100%;
      max-width: 380px;
      background: #ffffff;
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      text-align: center;
    }

    h3 {
      margin: 10px 0;
      font-weight: normal;
      color: #555;
    }

    h1 {
      margin-bottom: 20px;
    }

    input {
      width: 100%;
      padding: 12px;
      margin-bottom: 15px;
      border-radius: 4px;
      border: 1px solid #ccc;
      font-size: 14px;
    }

    button {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 4px;
      background: #4a90e2;
      color: #fff;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover {
      background: #357abd;
    }
  </style>
</head>

<body>
  <div class="container">
    <h3>YourApp – An app to CRUD</h3>
    <h1>Sign in</h1>

    <form autocomplete="off">
      <input type="text" name="username" placeholder="Username" required />
      <input type="password" name="password" placeholder="Password" required />
      <button type="submit">Login</button>
    </form>
  </div>
</body>
</html>

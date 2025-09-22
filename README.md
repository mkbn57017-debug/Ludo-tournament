<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <title>Ludo Tournament</title>
</head>
<body>
  <h1>🎲 Ludo Tournament System</h1>

  <h2>💰 টাকা জমা দিন</h2>
  <form method="POST">
    <label>নাম লিখুন:</label>
    <input type="text" name="name" required><br><br>

    <label>পরিমাণ (৳):</label>
    <input type="number" name="amount" required><br><br>

    <label>পেমেন্ট মেথড:</label>
    <select name="method">
      <option value="bkash">Bkash</option>
      <option value="nagad">Nagad</option>
      <option value="rocket">Rocket</option>
    </select><br><br>

    <button type="submit" name="submit">✅ জমা দিন</button>
  </form>

  <hr>
  <h2>📋 এডমিন প্যানেল</h2>
  <pre>
<?php
  if (isset($_POST['submit'])) {
      $name = $_POST['name'];
      $amount = $_POST['amount'];
      $method = $_POST['method'];

      $data = "নাম: $name | টাকা: $amount ৳ | পদ্ধতি: $method\n";

      file_put_contents("payments.txt", $data, FILE_APPEND);
      echo "✅ তথ্য জমা হয়েছে!\n\n";
  }

  if (file_exists("payments.txt")) {
      echo file_get_contents("payments.txt");
  } else {
      echo "এখনও কোনো ডাটা নেই।";
  }
?>
  </pre>
</body>
</html>

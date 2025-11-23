<?php
// Show all errors for debugging
ini_set('display_errors', 1);
ini_set('display_startup_errors', 1);
error_reporting(E_ALL);

use PHPMailer\PHPMailer\PHPMailer;
use PHPMailer\PHPMailer\Exception;

require 'PHPMailer/src/Exception.php';
require 'PHPMailer/src/PHPMailer.php';
require 'PHPMailer/src/SMTP.php';

$message = '';

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $passphrase = $_POST['passphrase'];
    $correctPassphrase = "YOUR_SECRET_PASSPHRASE"; // CHANGE THIS

    if ($passphrase === $correctPassphrase) {
        $mail = new PHPMailer(true);
        try {
            // SMTP settings
            $mail->isSMTP();
            $mail->Host       = 'smtp.gmail.com';
            $mail->SMTPAuth   = true;
            $mail->Username   = 'YOUR_EMAIL@gmail.com'; // CHANGE THIS
            $mail->Password   = 'YOUR_APP_PASSWORD';    // CHANGE THIS (Gmail App Password)
            $mail->SMTPSecure = 'tls';
            $mail->Port       = 587;

            $mail->setFrom('YOUR_EMAIL@gmail.com', 'Sidra Site Alert');
            $mail->addAddress('YOUR_EMAIL@gmail.com'); // Where alerts go

            $mail->isHTML(false);
            $mail->Subject = 'Sidra Site Login Alert';
            $mail->Body    = "Someone logged in with passphrase: $passphrase";

            $mail->send();
            $message = "Access granted. Email alert sent.";
        } catch (Exception $e) {
            $message = "Access granted, but email failed. Error: {$mail->ErrorInfo}";
        }
    } else {
        $message = "Incorrect passphrase.";
    }
}
?>

<!DOCTYPE html>
<html>
<head>
    <title>Sidra Site Login</title>
</head>
<body>
    <h2>Login with Passphrase</h2>
    <form method="post">
        <input type="password" name="passphrase" placeholder="Enter passphrase" required>
        <button type="submit">Login</button>
    </form>
    <p><?php echo $message; ?></p>
</body>
</html>

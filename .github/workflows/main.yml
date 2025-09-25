<?php
// 🚨 Unused variable (Code Smell)
$unusedVar = 100;

// 🚨 Function with no return type and poor naming (Code Smell)
function calc($a, $b) {
    return $a + $b;
}

// 🚨 Division by zero possible (Bug)
function divide($a, $b) {
    return $a / $b;
}

// 🚨 Hardcoded password (Security Vulnerability)
function getPassword() {
    return "12345"; // Weak password
}

// 🚨 SQL Injection risk (Security Vulnerability)
function getUser($id) {
    $conn = mysqli_connect("localhost", "root", "", "test");
    $sql = "SELECT * FROM users WHERE id = $id"; // Unsafe query
    $result = mysqli_query($conn, $sql);
    return mysqli_fetch_assoc($result);
}

// Call functions
echo "Sum: " . calc(10, 20) . "\n";
echo "Divide: " . divide(10, 0) . "\n"; // Division by zero
echo "Password: " . getPassword() . "\n";
print_r(getUser(1));
?>

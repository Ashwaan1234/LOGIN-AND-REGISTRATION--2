#include <iostream>
#include <fstream>
#include <string>
using namespace std;

// Function to register a new user
void registerUser() {
    string username, password;
    cout << "Enter a username: ";
    cin >> username;
    cout << "Enter a password: ";
    cin >> password;

    ofstream file;
    file.open(username + ".txt");  // File named after the username

    if (!file) {
        cout << "Error creating file!" << endl;
        return;
    }

    file << username << endl;
    file << password << endl;
    file.close();

    cout << "Registration successful!" << endl;
}

// Function to login an existing user
void loginUser() {
    string username, password;
    string storedUsername, storedPassword;

    cout << "Enter your username: ";
    cin >> username;
    cout << "Enter your password: ";
    cin >> password;

    ifstream file;
    file.open(username + ".txt");

    if (!file) {
        cout << "User not found!" << endl;
        return;
    }

    getline(file, storedUsername);
    getline(file, storedPassword);
    file.close();

    if (username == storedUsername && password == storedPassword) {
        cout << "Login successful!" << endl;
    } else {
        cout << "Invalid credentials!" << endl;
    }
}

int main() {
    int choice;

    cout << "1. Register\n2. Login\nChoose an option: ";
    cin >> choice;

    if (choice == 1) {
        registerUser();
    }
    else if (choice == 2) {
        loginUser();
    }
    else {
        cout << "Invalid choice!" << endl;
    }

    return 0;
}

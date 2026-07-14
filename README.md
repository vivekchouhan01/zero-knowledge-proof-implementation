# Zero Knowledge Proof (ZKP) Authentication Demo

A simple Python implementation demonstrating the basic concept of **Zero Knowledge Proof (ZKP)** authentication using SHA-256 hashing. This project shows how a secret can be verified without directly exposing it.

## 📌 Features

- Generate a proof from a secret value
- SHA-256 based hashing
- Random challenge generation
- Verify user input against the original secret
- Simple and beginner-friendly implementation

## 🛠️ Technologies Used

- Python 3
- hashlib
- os
- random

## 📂 Project Structure

```
.
├── zkp.py
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.x installed

### Installation

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository.git
```

Navigate to the project folder:

```bash
cd your-repository
```

Run the program:

```bash
python zkp.py
```

## 💻 Example Output

```
Proof: 4a9d8b...
Enter the card to verify: spade_two
Verified: True
```

If an incorrect secret is entered:

```
Enter the card to verify: heart_ace
Verified: False
```

## 📖 How It Works

1. A secret value is selected.
2. The secret is hashed using SHA-256 with a random salt.
3. A proof is generated using a random challenge.
4. The user enters the secret for verification.
5. The entered value is hashed and compared with the stored hash.
6. If both hashes match, verification succeeds.

## ⚠️ Disclaimer

This project is intended **only for educational purposes** to demonstrate the basic principles of Zero Knowledge Proofs. It is **not suitable for production environments or real-world authentication systems**.

## 📚 Future Improvements

- Interactive challenge-response protocol
- Multiple authentication rounds
- Better cryptographic implementation
- GUI version
- Network-based verification

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

## 📄 License

This project is licensed under the MIT License.

VIVEK CHOUHAN

INTERN ID-CITS5704

---

⭐ If you found this project helpful, consider giving it a star on GitHub!

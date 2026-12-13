# Golang_Mini-Projects

A collection of Go (Golang) mini-projects merged into a single repository, covering CLI fundamentals and basic HTTP server concepts.

## Prerequisites

- **Go** (1.10 or later recommended) installed and available on your `PATH`.
- **Git** for cloning the repository:
  ```bash
  git clone https://github.com/aj11anuj/Golang_Mini-Projects.git
  cd Golang_Mini-Projects
  ```

## Repository Structure

```text
Golang_Mini-Projects/
├── README.md
├── assets/                   # Screenshots used in README.md
├── Ticket_booking_application/
│   ├── README.md
│   ├── main.go               # Main CLI conference ticket booking application
│   ├── arr_and_slices.go     # Notes & examples: arrays and slices
│   ├── con_and_loops.go      # Notes & examples: conditionals and loops
│   ├── User_input_valid.go   # Notes & examples: input validation & operators
│   ├── func.go               # Notes & examples: functions and variable scoping
│   ├── packages.go           # Notes & examples: splitting code across files/packages
│   └── Advance.go            # Notes & examples: maps, structs, and goroutines
└── Webserver/
    ├── README.md
    ├── webserver.go          # Basic net/http web server on port 8080
    └── static/
        ├── index.html        # Static landing page served at /
        └── form.html         # HTML form submitting POST requests to /form
```

## Projects

### 1. Ticket Booking Application (`Ticket_booking_application/`)

A command-line conference ticket booking application in Go (configured for `"Kubecon"` with 100 total tickets). It prompts the user for their first name, last name, email address, and number of tickets, updates the remaining ticket count, and prints a booking confirmation.

The folder also includes standalone topic files documenting Go fundamentals:

| File | Description |
| :--- | :--- |
| `main.go` | Runnable CLI ticket booking program (`fmt.Scan`, variables, basic conditional check). |
| `arr_and_slices.go` | Practice snippets demonstrating fixed-size arrays and dynamic slices (`append`). |
| `con_and_loops.go` | Practice snippets for `for` loops, `range`, `if`/`else if`/`else`, and `switch`. |
| `User_input_valid.go` | Practice snippets for validating name length, email format (`@`), ticket count, and city. |
| `func.go` | Practice snippets for defining functions and variable scoping. |
| `packages.go` | Notes on organizing multiple Go files under a package. |
| `Advance.go` | Practice snippets for `map`, `struct`, and concurrency concepts. |

#### How to Run

1. Make sure [Go](https://go.dev/dl/) is installed (`go version`).
2. Navigate to the project directory:
   ```bash
   cd Ticket_booking_application
   ```
3. Run the main booking CLI:
   ```bash
   go run main.go
   ```

#### Sample Output

![Ticket Booking CLI Output](./assets/ticket-booking-cli.png)

---

### 2. Webserver (`Webserver/`)

A basic Go HTTP server built with the standard library `net/http` package, configured to listen on port `8080` and handle:
- `/` — Serves static files from `./static` via `http.FileServer`
- `/hello` — GET endpoint returning `"hello!"`
- `/form` — Form handler route (`/form`)

#### How to Run

1. Make sure [Go](https://go.dev/dl/) is installed (`go version`).
2. Navigate to the project directory:
   ```bash
   cd Webserver
   ```
3. Run the server:
   ```bash
   go run webserver.go
   ```
4. Open `http://localhost:8080`, `http://localhost:8080/hello`, or `http://localhost:8080/form.html` in your browser.

#### Sample Output

**Server running in terminal:**

![Webserver Terminal Output](./assets/webserver-terminal.png)

**Home page (`/`):**

![Webserver Static Home Page](./assets/webserver-home.png)

**Hello endpoint (`/hello`):**

![Webserver Hello Endpoint](./assets/webserver-hello.png)
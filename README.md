# 🚀 aws-lambda-go

A high-performance Go template for AWS Lambda, optimized for **Amazon Linux 2023** and **AWS Graviton** processors.

This implementation follows the patterns established in the official [aws-lambda-go](https://github.com/aws/aws-lambda-go) repository but utilizes modern Go 1.24 features for tool management.

## 🛠️ Quick Start

This project uses the **Go 1.24+ `tool` directive**. You do not need to install `task` globally; it is managed as a project dependency.

### 1. Sync Dependencies & Tools

Download the Lambda SDK and the `task` build tool into your local module cache.

```bash
go mod tidy

```

### 2. Build for Lambda

Compile the binary for the **ARM64** architecture and package it into a zip file ready for upload.

```bash
go tool task build

```

---

## ⚡ Architecture & Performance

This build is designed for **AWS Graviton2** and **Graviton3** processors.

### Why ARM64 (Graviton)?

* **Cost:** ARM64 duration charges are **20% lower** than x86-64.
* **Performance:** Graviton3 offers up to **25% better compute performance** over Graviton2.
* **Efficiency:** Faster cold starts and better floating-point performance for Go binaries.

### ⚠️ Important: The CGO Exception

If your application uses **CGO** (e.g., for SQLite or specific cryptographic libraries), cross-compiling for `arm64` can be complex.

* **Recommendation:** If you cannot easily cross-compile your C code, switch the `GOARCH` in your Taskfile to `amd64`.
* **Note:** x86-64 (`amd64`) does not benefit from Graviton pricing but offers broader compatibility for legacy C libraries.

---

## 🚀 Deployment Checklist

1. **Runtime:** Select `Amazon Linux 2023`.
2. **Architecture:** Select `arm64` (to match the default build).
3. **Handler:** Ensure the handler is set to `bootstrap`.
4. **Upload:** Use the generated `lambda-handler.zip`.

---

## 📄 File Structure

* `main.go`: Your Lambda entry point.
* `Taskfile.yml`: Build automation logic.
* `go.mod`: Manages both `aws-lambda-go` and the `task` tool via the 1.24 `tool` directive.

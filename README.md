This `README.md` captures my journey from a local Mac environment to a running Rust unikernel on Unikraft Cloud. It highlights the "musl" breakthrough we achieved and provides a repeatable blueprint for your next projects.

---

# 🚀 Lessons Learned: Rust Unikernels on Unikraft Cloud

This guide documents the successful workflow for deploying a **statically linked Rust binary** as a Uniprogrammed Unikernel on Kraft Cloud from a macOS host.

---

## 1. Clean Environment Setup

Before starting, ensure a fresh installation of the KraftKit CLI.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://get.kraftkit.sh | sh

```

*Note: If you had older versions, this ensures you have the `cloud` subcommands enabled.*

---

## 2. The macOS Cross-Compiler (The "Why")

**The Challenge:** macOS uses the Mach-O binary format, while Unikraft Cloud (KVM/Firecracker) requires **ELF 64-bit** binaries. Furthermore, standard Linux binaries often depend on `glibc`, which is too "heavy" for a lean unikernel.

**The Solution:** We use the `musl` libc because it allows for **100% static linking**. This means the binary contains everything it needs to run, with no external `.so` dependencies.

**Installation:**

```bash
brew install messense/macos-cross-toolchains/x86_64-unknown-linux-musl

```

* **Result:** You now have `x86_64-unknown-linux-musl-gcc` to handle any C dependencies your Rust crates might pull in.

---

## 3. Authentication & Token Management

To interact with the cloud, you must authenticate and secure your session.

1. **Login:**
```bash
kraft login

```


2. **Exporting the Token:** To avoid re-logging in and to use the token in CI/CD or scripts:
```bash
export KRAFTCLOUD_TOKEN=$(cat ~/.config/kraftkit/auth.json | jq -r '.["auths"]["index.nodes.kraft.cloud"]["auth"]')
echo $KRAFTCLOUD_TOKEN  # Verify it's loaded

```



---

## 4. Useful Kraft Commands

| Action | Command |
| --- | --- |
| **List Images** | `kraft cloud img ls` |
| **List Instances** | `kraft cloud instance ls` |
| **Check Logs** | `kraft cloud instance logs <name>` |
| **Remove Instance** | `kraft cloud instance rm <name>` |
| **Remove Image** | `kraft cloud img rm <image-name>` |

---

## 5. Project Structure (Hello World)

Your project directory should look like this:

```text
.
├── .cargo/
│   └── config.toml   <-- Crucial: Tells Cargo to use the musl linker
├── Cargo.toml        <-- Standard Rust manifest
├── Kraftfile         <-- Kraft Cloud deployment instructions
├── dist/             <-- Final binary home
└── src/
    └── main.rs       <-- "Hello, Unikraft!"

```

### Key Config Files:

**`.cargo/config.toml`**

```toml
[target.x86_64-unknown-linux-musl]
linker = "x86_64-unknown-linux-musl-gcc"

```

**`Kraftfile`**

```yaml
spec: v0.6
name: my-rust-app
rootfs: ./dist
cmd: ["/my-binary"]

```

---

## 6. Building the Rust Binary

Use the `musl` target explicitly:

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl

```

---

## 7. Preparing for Deployment

Kraft Cloud expects the binary in a specific location (referenced by your `Kraftfile`).

```bash
mkdir -p dist
cp target/x86_64-unknown-linux-musl/release/your-binary-name dist/my-binary

```

> **Pro Tip:** Verify the file type before deploying:
> `file dist/my-binary`
> Should return: `ELF 64-bit LSB executable, ..., statically linked, stripped`

---

## 8. Deploying to the Cloud

Deploy to your preferred metro (e.g., Frankfurt):

```bash
kraft cloud deploy --metro fra

```

---

## 9. Monitoring & Post-Mortem

If the instance says `state: stopped` (stop reason: **shutdown**), it usually means your program finished its execution successfully!

Check the output to confirm:

```bash
kraft cloud instance logs <instance-name>

```

**Expected Output:**
`Hello, Unikraft Cloud! My first Rust unikernel is alive.`

---

**Would you like me to add a section on how to add a web server (like Axum) so the instance stays "Online"?**










======
It was a big pain to get position independent executable binary fine on mac.
first, I had to Install messense/macos-cross-toolchains/x86_64-unknown-linux-musl

then set in Cargo.toml
[target.x86_64-unknown-linux-musl]
linker = "/opt/homebrew/bin/x86_64-unknown-linux-musl-gcc"
rustflags = [
    "-C", "relocation-model=pie",
    "-C", "link-arg=-static-pie"
]


then create .cargo/config.toml
[target.x86_64-unknown-linux-musl]
linker = "/opt/homebrew/bin/x86_64-unknown-linux-musl-gcc"
rustflags = [
    "-C", "relocation-model=pie",
    "-C", "link-arg=-static-pie"
]


and then build using: cargo build --release --target x86_64-unknown-linux-musl

then verify if it was DYN
kraft-cli % /opt/homebrew/bin/x86_64-unknown-linux-musl-readelf -h target/x86_64-unknown-linux-musl/release/kraft-cli | grep Type
  Type:                              DYN (Position-Independent Executable file)

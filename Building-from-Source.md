## Building from Source

### Prerequisites

> [!TIP]
> If V is not installed yet, please refer to https://github.com/vlang/v#installing-v-from-source

Make sure your V installation is up to date.

```sh
v up
```

Clone the repository

```sh
# E.g., doing a lightweight, filtered clone
git clone --filter=blob:none https://github.com/ttytm/vzit
```

### Build and run the app during development

```sh
v run .
```

### Build the release version

```sh
v -cc gcc -prod .
```

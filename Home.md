
# QEMU-Setup

### 1. Repository klonen:

```console
$ git clone https://git.imp.fu-berlin.de/koenigl/qemu-portux.git
```

### 2. Build-Ordner erstellen
```console
$ mkdir qemu-build 
$ cd qemu-build
```
### 3. Build-Konfigurationsdatei generieren
```console
$ ../qemu-portux/configure --target-list=arm-softmmu --disable-werror
```
### 4. Kompilieren

```console
$ make
```
oder multithreaded (schneller)
```console
$ make -j$(nproc)
```

## Mögliche Fehler
Falls die Meldung ```ERROR: pkg-config binary 'pkg-config' not found``` erscheint:
```console
$ sudo apt update
$ sudo apt install pkg-config
```

Falls die Meldung ```ERROR: glib-2.48 gthread-2.0 is required to compile QEMU``` erscheint:
```console
$ sudo apt update
$ sudo apt install libglib2.0-dev
$ sudo apt install libpixman-1-dev
```

# Sonstige Bibliotheken
```
sudo apt install gcc-arm-none-eabi
```


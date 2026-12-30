# Changelog

### 7.1.1 released 30-Dec-2026

* fix: store conversion descriptors as `iconv_t` instead of boxing them as a
  generic pointer, fixing builds where `iconv_t` is not pointer-sized (#26)

* fix: export `luaopen_iconv` with default visibility, fixing `require` on
  platforms (e.g. Android/Termux) that build with hidden symbol visibility (#19)

---

### 7.1.0 released 30-Oct-2023

* fix: rockspecs for MacOS

* feat: `iconv.new` now returns a second value in case of errors

---

### 7.0.0 released 17-Oct-2023

* First release from its new Lunar Modules home

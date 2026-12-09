## 📝 Summary

What does this pull request change, and why?

## 🔗 Related Issue

Closes #

## 🧩 Type of Change

- [ ] Firmware
- [ ] Dashboard
- [ ] Hardware or wiring docs
- [ ] Documentation
- [ ] Build or repository configuration

## 🏗️ Architecture Checklist

- [ ] Layer direction respected (`main → APP → SRV → HAL → MCAL → ESP-IDF`)
- [ ] Only MCAL (and `main` for OS primitives) includes ESP-IDF headers
- [ ] Pins and tunables are defined only in the `config` component
- [ ] Public headers of HAL, SRV, and APP contain no ESP-IDF includes
- [ ] Intra-layer dependencies are acyclic

## 🧪 Testing

- [ ] Unit tests added or updated and passing on the PC
- [ ] Tested on target (describe below)
- [ ] Bench test performed against a reference (describe below)
- [ ] Not tested (explain why)

Test notes:

## 📚 Documentation

- [ ] Relevant Markdown files updated
- [ ] MQTT topic or payload changes documented in `docs/mqtt-topics.md`
- [ ] CHANGELOG updated
- [ ] No unverified accuracy or performance claims added

## 🔒 Safety and Secrets

- [ ] No credentials, keys, or certificates committed
- [ ] No change that raises the documented voltage or current limits without updating the electrical safety document
- [ ] Any dashboard numbers are labeled as demo data unless they are real measurements

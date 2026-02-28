# Swell Public License (SPL) 1.0

A software license inspired by the Mozilla Public License 2.0, with an added requirement for commercial users to contribute 5% of Net Revenue to the Swell Foundation — a non-profit dedicated to funding software projects that benefit people.

---

## What Is the Swell Public License?

The SPL is a **weak copyleft** license. This means:

- You can freely use, modify, and distribute SPL-licensed software
- If you modify the covered source files, your modifications must also be released under the SPL
- You can combine SPL software with code under other licenses (e.g., proprietary code) in a larger product — as long as the SPL-covered files stay under the SPL

The key addition over standard open-source licenses is the **Swell Foundation Contribution** clause (Section 4).

---

## The 5% Contribution Requirement

Any for-profit entity that uses SPL-licensed software to generate revenue must contribute **5% of Net Revenue** to the Swell Foundation.

### What counts as Net Revenue?

**Net Revenue** = gross revenue from products/services using the software, minus direct costs of delivery (hosting, payment processing, cost of goods sold, third-party service fees directly tied to delivery).

It does **not** deduct salaries, marketing, taxes, or general overhead.

### Who must contribute?

Any **for-profit person or entity** whose product or service incorporates, uses, or is built upon SPL-licensed software and generates revenue.

### Who is exempt?

- **Non-profit organizations** (e.g., 501(c)(3) or equivalent) using the software for their non-profit mission
- **Small projects** — anyone whose Net Revenue from SPL-covered software is under **USD $10,000 per year**
- **Non-commercial use** — personal projects, research, education

### When are payments due?

Annually, within **90 days** of the end of each calendar year (or your fiscal year, if you apply that consistently).

### Where do payments go?

The **Swell Foundation** — a non-profit being established by SW3LL Systems to fund software projects that benefit people.

> **Note:** The Swell Foundation is in the process of being formally established as a 501(c)(3). Payment instructions will be published at [swellfoundation.org] once the foundation is active. This repository will be updated with full payment details at that time.

---

## The Swell Foundation

The Swell Foundation's mission is to direct funding toward open-source software and technology projects that create broad public benefit. Contributions collected under this license are invested back into the software ecosystem — supporting developers, maintainers, and projects that improve people's lives.

---

## How to Apply This License to Your Software

Add the following notice to each source file you want to cover:

```
This Source Code Form is subject to the terms of the Swell Public
License, v. 1.0. If a copy of the SPL was not distributed with this
file, You can obtain one at github.com/SW3LL-SYSTEMS/swell-license.
```

Include a copy of the full `LICENSE` file in your repository.

---

## Key Differences from MPL 2.0

| Feature | MPL 2.0 | SPL 1.0 |
|---|---|---|
| Copyleft scope | File-level (weak) | File-level (weak) |
| Commercial use | Unrestricted | Requires 5% Net Revenue contribution |
| Revenue sharing | None | 5% to Swell Foundation |
| Exemptions | None | Non-profits, <$10k/yr, non-commercial |
| License steward | Mozilla | SW3LL Systems |

---

## Frequently Asked Questions

**Q: Does the 5% apply to my entire company's revenue?**
A: Only to the Net Revenue from products or services that use the SPL-licensed software. If you use it in one product out of many, only that product's Net Revenue is counted (using a good-faith allocation if necessary).

**Q: What if I can't separate the software's contribution to revenue from other components?**
A: Make a reasonable, good-faith allocation and document your methodology. Section 4.5 of the license covers this.

**Q: Does this license allow me to keep my proprietary code private?**
A: Yes. Only modifications to SPL-covered files must be released under the SPL. Your own separate code can remain proprietary.

**Q: Is this an OSI-approved open-source license?**
A: No. The revenue-sharing clause is not compatible with the OSI Open Source Definition, which prohibits restrictions on commercial use. The SPL is a source-available, copyleft license with a contribution obligation.

**Q: Who enforces the 5% requirement?**
A: SW3LL Systems and the Swell Foundation. Failure to contribute is a material breach that terminates your license rights, subject to a 30-day cure period.

---

## License

The Swell Public License 1.0 itself is published by SW3LL Systems. The full text is in the [LICENSE](./LICENSE) file in this repository.

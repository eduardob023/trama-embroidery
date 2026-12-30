# Help build Trama, a free embroidery tool for women running small businesses in Brazil

**I’m looking for volunteer developers, computer vision engineers, and AI agent builders to help turn artwork into reliable machine embroidery.**

Imagine a customer asks you to embroider “João” on a baptism towel. You have the machine, the thread, and the skills. But before you can stitch a single letter, you need software that tells the needle where to go. Even a small mistake can ruin a towel you’ve already paid for.

Here in Brazil, a US$200–500 software license can mean roughly R$1,000–2,500 at an exchange rate of five reais to the dollar. For someone earning a living by personalizing towels, shirts, and baby clothes, that can put the software out of reach.

That’s why I started **Trama**. I want a woman running an embroidery business from home to be able to type a name, import a logo, estimate the cost of an order, and make a machine-ready file without paying for every design.

## What already works

Trama 1.3 runs locally on Windows, with a Brazilian Portuguese interface, 15 lettering styles, stitch previews, cost estimates, and PES and DST export. The core workflow works offline without a paid AI service. We use Python, OpenCV, NumPy, Pillow, pyembroidery, and JavaScript.

## Where your code could help

- **Computer vision and typography.** Keep the tilde in “João”, the dot in “Lívia”, and the openings in small letters intact when a design is scaled down.
- **Path planning.** Reduce jumps and unnecessary thread travel without stitching across empty spaces. On one six-color test design, we reduced jumps from 61 to 53, but the sewn path grew from 12.86 to 18.30 meters. We need better ways to balance those trade-offs.
- **AI agents and testing.** Build a local tool that compares an image with its stitch plan, flags missing details, and turns failures into reproducible tests. Keep customer artwork on the user’s computer and changes subject to human review.
- **File formats and reliability.** Help verify that stitch coordinates, color changes, and hoop limits survive PES and DST export.

## A small first contribution

Could you write a test that tells us when the tilde disappears from “João” at a smaller size? A failing test with a clear explanation would already move this project forward. No embroidery machine or prior embroidery experience is required for that task.

**Please open an issue or [join the contributor thread](https://github.com/eduardob023/trama-embroidery/issues/1). Tell us which part you’d like to work on and one small change you’d like to try.** English and Portuguese are both welcome. I’ll use GitHub Issues to coordinate technical work and share the relevant examples.

The goal is simple. When an embroiderer gets an order, the cost of software shouldn’t be the reason she has to turn it down.

## Starter tasks

- [Add a regression test for the tilde in small Portuguese lettering](https://github.com/eduardob023/trama-embroidery/issues/2)
- [Benchmark stitch routing against jumps, thread travel, and coverage](https://github.com/eduardob023/trama-embroidery/issues/4)
- [Prototype an offline agent to find missing details in stitch plans](https://github.com/eduardob023/trama-embroidery/issues/3)
- [Verify PES and DST exports for a rotated two-color design](https://github.com/eduardob023/trama-embroidery/issues/5)

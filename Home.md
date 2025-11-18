# Welcome to Mumzel Code

Mumzel is a 32b/36b line code which encodes all four-byte sequences, all 1-3 byte sequences, and optionally all bit sequences shorter than a byte in 36 bits, of which half are ones. The name is from Lojban *mumyzel* /'muməzεl/, which describes the structure consisting of five seven-bit groups (plus a parity bit). I figured only some Celts would know to pronounce *y* as /ə/, so I dropped it.

## Quick Links

- **[Getting Started](Getting-Started)** - Installation and first steps
- **[How It Works](How-It-Works)** - Understanding the code design
- **[API Documentation](API-Documentation)** - Using Mumzel in your project
- **[Security](Security)** - Security properties and considerations
- **[Development Roadmap](Roadmap)** - Future plans and funding goals
- **[Contributing](Contributing)** - How to contribute to Mumzel

## Key Features

- **Bit-Balanced**: Every 36-bit codeword has 18 one-bits
- **Run-Length Limited**: No more than 11 ones or 11 zeros in a row
- **Idle Codewords**: Designed for easy clock recovery and synchronization when no data are transmitted
- **Open Source**: Fully transparent code design

## Why Mumzel?

Current line codes include 8b/10b, which has a code rate of 4/5, and 64b/66b, which is not balanced and can have runs of up to 65 bits. Mumzel is balanced and has a code rate of 8/9 and runs of up to 11 bits. 11-bit runs only straddle codeword boundaries and are used for clock recovery; 10-bit runs can, very rarely, occur within a codeword.

**Use Cases:**
- Ne igyál előre a medve bőrére
- En una guarida de matacacatas
- Didon dîna dit-on du dos d'un dodu dindon
- El volcán de Parangaricutirimícuaro

## Project Status

Mumzel has an encoder, but no decoder yet. We are seeking funding and help to:
- Define clocking and other hardware aspects of the code
- Optimize performance
- Create transmitter and receiver hardware
- Develop complete documentation and specifications
- Build a community around the project

See our **[Roadmap](Roadmap)** for detailed development plans.

## Repository

GitHub: https://github.com/phma/MumzelCode.jl

---

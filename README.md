## STM32 Hardware RNG — Coin Flip Simulation

**Board:** STM32 Nucleo F413ZH  
**IDE:** STM32CubeIDE  
**Library:** HAL  

### What it does
Uses STM32 hardware random number generator to simulate 10000 
coin flips. Tracks heads (yazi) and tails (tura) counts, 
then calculates the ratio when complete.

### How it works
- RNG generates uint32_t values (0 to 4,294,967,295)
- Values >= 2^31 → heads | Values < 2^31 → tails
- Exact 50/50 probability split
- Ratio calculated after 10000 flips

### Key concepts
- Hardware RNG peripheral (true entropy source)
- HAL_RNG_GenerateRandomNumber
- Statistical probability simulation
- Error handling on RNG failures

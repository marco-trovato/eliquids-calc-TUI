**UPDATE:** Project has moved [here](https://gitlab.com/Linkinverse/eliquids-calc-tui).

# E-liquids recipes calculator for the terminal

Single executable with no installation, completely offline and written in Go.

![](screenshot.jpg)

## How to build

```
go mod init eliquid-calc-tui
go mod tidy
go build eliquid-calc-tui
```

(Binaries for Linux and windows are included)

## Features

* Multiplatform, single file with no installation
* Very easy to use, onscreen instructions, mouse support
* Save and Load recipes to simple plain-text CSV files
* It uses bubbles/bubbletea Go libraries for terminal user interfaces
* On-the-fly recipe calculation as you type
* Correct PG calculation compared to [e-liquid-recipes](https://e-liquid-recipes.com) (double-checked with: [misteliquid](https://www.misteliquid.co.uk/blog/diy-vape-juice-calculator), [vapinghardware](https://vapinghardware.com/calculators/e-liquid-calculator), [eJuice Me Up](https://ejuice.breaktru.com), [vampirevape](https://www.vampirevape.co.uk/advanced-mixing-calculator))

## Similar programs

Inspired by [EjuiceCalculator](https://github.com/lwturkjr/EjuiceCalculator) which uses Python and [vapecalc-cli](https://github.com/muvment/vapecalc-cli) which has an error in the calculation simply doing:

`base_total=$(awk "BEGIN{print($batch_total - ($nic_total + $flav_total))}")`

(This ignores the target PG/VG ratio completely! It just fills the remaining space without considering the target ratio you want.)

## License

GNU General Public License 3

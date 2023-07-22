# Troubleshooting STM32
If you are using STM32 and are receiving errors when you try to cargo run --release, please check the following:

* You are specifying the correct --chip <chip-target> on the command line, OR
* You have set .cargo/config.toml's run line to the correct chip, AND
* You have changed examples/<your STM32 chip family>/Cargo.toml's embassy-stm32 dependency's feature to use the correct chip (replace the existing stm32xxxx feature)
* At this point the project should run. If you do not see a blinky LED for blinky, for example, be sure to check the code is toggling your board's LED pin.
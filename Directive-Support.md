[Canonical MIPS directives](https://nsec.sjtu.edu.cn/data/MK.Computer.Organization.and.Design.4th.Edition.Oct.2011.pdf#%5B%7B%22num%22%3A3375%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22FitH%22%7D%2C482%5D)

# Preprocessor Directives

These directives are put into effect **before** parsing occurs

| Directive Name | Implementation Status | Notes |
| -------- | ------- | ------- |
| eqv | :white_check_mark: | | 
| include | :white_check_mark: | |
| macro | :white_check_mark: | |

# Assembler Directives

These directives are put into effect **after** parsing and **during** assembly

| Directive Name | Implementation Status | Notes |
| -------- | ------- | ------- | 
| align | | |
| ascii | | |
| asciiz | | |
| byte | | |
| data | Sort of | Need to decide on executable format before implementing this | 
| extern | | |
| float | | |
| globl | | |
| half | | |
| kdata | | |
| ktext | | |
| set | | |
| space | | |
| text | :white_check_mark: | |
| word | | |
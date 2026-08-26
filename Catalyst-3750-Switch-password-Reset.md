 Catalyst 3750 reset
 Using this documentation:
[catalyst-2950-series-switches](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)


Steps:

1. Install Putty/ load up putty

2. When turning on the switch, hold the mode button while you plug in the power cord. Continue holding down until the SYSled button lights green. 

3. Use these setting in serial

> Bits per second (baud): 9600
>
> Data bits: 8
>
> Parity: None
>
> Stop bits: 1
>
> Flow Control: Xon/Xoff

4. Input the `flash_init` command.

5. Input  `dir flash: `

6. rename `flash:config.text flash:config.old`

7. Input `boot`

This is the intended output from the cisco documentation:
"!--- Output suppressed. 
!--- This output is from a 3500XL switch. Output from other switches 
!--- will vary slightly."

8. Enter "n" at the prompt to abort the initial configuration dialog.

   _Press return to get started_

9. en to enter enable mode.

10. Input `rename flash:config.old flash:config.text `

11. Copy to memory `copy flash:config.text system:running-config`

12. Now you can rewrite the password:

To overwrite a existing secret password

`enable secret <new_secret_password>`

To overwrite a exisiting enable password:

`enable password <new_enable_password>`

13. Enter exit and then input `write memory`

# Perquisites

STM32 programming software:
https://www.st.com/en/development-tools/stm32cubeprog.html

Latest Release of SympleAF Firmware:
https://github.com/AlistairSymonds/SympleAstroFocus/releases

An STM32 programmer (Such a cheap ST-LINKv2)


Connect

![](https://i.imgur.com/VpeO5pb.png)

Using the STM32 programmer app, follow these steps (locations labelled above)
1. Select the "Erasing & programming" tab from the bar at the left
2. Connect to the ST LINK programmer at the top right (You may need to update the STLINK's firmware, just follow instructions presented)
3. Browse to the downloaded firmware file
4. If select the verify - you can tick skip flash erase if upgrading from previous version to save user config.
5. Click the start programming button and after a few seconds you should see a green success message in the bottom console.


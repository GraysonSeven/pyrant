![Pyrant: design, engrave and cut](banner.png)

# Pyrant

Design, engrave and cut with GRBL lasers. Free of charge, for Windows 10 and 11 (64 bit). No account, no advertising, and it works without the internet.

**The first version is not out yet.** It will appear under [Releases](../../releases) after its last tests on a real laser.

> This is a test version. So far it has been tried with a simulated laser and one real one, an AlgoLaser DIY KIT 10 W. Try every new material on scrap first.

## What it does
- **Design:** shapes, text, pen, points, align, weld and subtract, grid copies, packing on a sheet.
- **Pictures:** eight ways to turn a photo into a burn, contrast and light, crop, woodcut lines, tracing, and photos without their background.
- **Files:** opens SVG, PDF, DXF, PNG, JPG, BMP, GIF, TIFF and G-code.
- **Layers:** cut, fill and picture settings, several passes, tabs, and a list of your materials.
- **Keychains:** photos go into a holder or a sheet by themselves, front and back, with names.
- **Preview:** every line of the job, with the time it takes.

## Which lasers
Lasers with GRBL 1.1 or grblHAL, a USB connection and homing switches. Set yours up once under **Laser Tools > My laser**.

## Install
1. Run the setup file. It needs no administrator rights.
2. Windows may say that it does not know the publisher, because the file is not signed. The checksum beside the download shows whether your file is the right one: `Get-FileHash .\Pyrant-Setup-<version>.exe` in PowerShell must give the same number.
3. Read **Help > User guide** before the first burn.

## Safety
A laser can blind people for life, start a fire and make toxic smoke. Never leave it alone while it is on, wear glasses made for its wavelength, extract the smoke, and never burn PVC or vinyl. The full terms are in [TERMS.txt](TERMS.txt), and are shown by the installer and under **Help > About Pyrant**. There is no warranty.

## Something does not work
In the app: **Help > Copy a problem report**, then open an [issue](../../issues) here and paste it. Read it first: issues are public.

## Developer
Developed by Charles Lioc. More of his work: [icharles.pages.dev](https://icharles.pages.dev/).

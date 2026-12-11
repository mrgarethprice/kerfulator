# Kerfulator

A kerf bending calculator. Tell it about your board, blade and the bend you want, and it tells you how many saw kerfs to cut, how deep, how far apart and exactly where.

Live app: https://mrgarethprice.github.io/kerfulator/

## Inputs

- Units: millimetres or inches
- Material thickness
- Uncut skin: the wood left under each cut
- Bend angle
- Radius or tangent length, measured on the inside or outside face
- Blade thickness
- Curve shape: even, or sharper or blunter

Tangent length is the distance from the corner, where the two straight parts would meet if extended, to each end of the curve. It works for bends under 180°.

## Results

- Number of kerfs and their spacing, centre to centre
- Blade height (cut depth)
- First cut from the start of the bend
- Bend length when flat
- Wood left between cuts
- Inside and outside radius
- How far each kerf closes
- Every cut position, with a Copy button

Click any result to highlight it on the drawings of the bent board and the flat cut layout.

## How it works it out

- Each kerf hinges at the top of the uncut skin. When the bend is done, a kerf can close by at most one blade width at the inside face.
- Fewest kerfs = bend angle (radians) × cut depth ÷ blade thickness, rounded up. Because of the rounding, each kerf usually closes a little less than fully.
- Bend length is measured at the middle of the uncut skin. Kerfs are spread evenly along it, with the first half a spacing in from the start.
- Radius from tangent length = tangent length ÷ tan(angle ÷ 2).
- Curve shape keeps the same kerfs and bend length but moves the kerfs closer together toward the middle (sharper) or toward the ends (blunter). Each kerf still closes by the same amount, so the bend angle doesn't change. The curve gets tighter where the kerfs are closer together. The radius you enter becomes the average radius, and spacing and the wood between cuts vary along the bend. At full strength, the kerfs are seven times closer together in the tightest part than in the loosest.

The numbers come from geometry and assume the wood bends evenly. Make a test bend in scrap before cutting the real piece.

## Running it

It's one HTML file with no build step and no dependencies. Open `index.html` in a browser, or serve the folder from any static host. The page uses the system font, so it makes no network requests. Your last inputs are saved in the browser's local storage.

## Licence

MIT. See [LICENSE](LICENSE).

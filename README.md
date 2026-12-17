# 3D Uniform Configurator

A browser-based 3D uniform preview and quote-request interface. Users can inspect a 3D shirt model, rotate and fit the view, choose a base color, select a model part when available, and prepare a uniform quote request.

## Features
- Interactive 3D model viewer powered by Google's `<model-viewer>`
- Camera controls, auto-rotation, fit, and reset actions
- Base-color picker applied to supported model materials
- Optional material and size selection
- Quote-request drawer with name, quantity, contact, and notes fields
- WhatsApp quote message generation
- Responsive layout for desktop and mobile

## Tech
- HTML, CSS, and vanilla JavaScript
- Google model-viewer web component
- GLB 3D model asset

## Run locally
The project is a static HTML page. Clone the repository and open `tshirt.html` in a modern browser, or serve the folder with a local static server.

```bash
git clone https://github.com/Prathamesh2400/tshirt.git
cd tshirt
python -m http.server 8000
```

Open `http://localhost:8000/tshirt.html`.

## Important configuration
Before using this as a live business tool, verify the contact destinations configured in `tshirt.html`:
- WhatsApp destination number
- Form submission email endpoint

Do not publish private customer data or credentials in this repository. Test form submission with non-sensitive sample data before sharing the page.

## Repository contents
- `tshirt.html` — configurator UI and interaction logic
- `t_shirt (16).glb` — 3D model asset

## Author
**Prathamesh Kulkarni**  
[GitHub](https://github.com/Prathamesh2400) · [LinkedIn](https://www.linkedin.com/in/prathamesh-kulkarni-150b39352)

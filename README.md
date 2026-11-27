# theta2k23-PHP

The PHP version of the [Theta 2k23](https://github.com/AbiXnash/theta2k23) fest website. The pages are the same, but
each one pulls in the shared header and footer with PHP `include`, so they're edited in one place.

| Path | What it is |
|------|------------|
| `index.php`, `about.php`, `clusters.php`, `contact.php` | Main pages (include `header.html` and `footer.html`) |
| `<Cluster>/<Cluster>.php` | One folder per cluster (Access, Biogenesis, Electronica, Emulsion, Equilibria, Informatica, Mathematica, Optica, Pabbaja, Robotics and Sportiva), each with its own `css/`, `images/` and `js/`, including `hf/clustersheader.html` and `hf/clustersfooter.html` |
| `css/`, `js/`, `images/` | Site-wide assets |
| `error/` | Placeholder login and register pages |

There's no database or form handling: PHP is only used for the includes.

## Run it

```bash
php -S localhost:8000
```

Then open http://localhost:8000.

## License

MIT, see [LICENSE.md](LICENSE.md).

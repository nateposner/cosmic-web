# Cosmic Web

**Live site: https://nateposner.github.io/cosmic-web/**

An interactive 3D map of the nearby universe. About 43,000 real galaxies from the 2MASS Redshift Survey are drawn as glowing points and joined into a web, out to roughly a billion light-years from the Milky Way. Drag to orbit, scroll or pinch to zoom, and click a galaxy to fly to it and read what it is. A guided tour explains the filaments, walls and voids, and optional layers show the reconstructed matter density and the predicted flow of galaxies.

![The whole web](docs/overview.png)

Built with Three.js and custom GLSL shaders. Distances come from redshifts (I'm aware of the accuracy caveats), and the links between galaxies are computed rather than observed, [DATA.md](DATA.md) explains every source and assumption.

This repo holds the published build of the site.

## Credits

Galaxy data: the 2MASS Redshift Survey (Huchra et al. 2012), with groups from Tully (2015), nearby distances from Karachentsev et al. (2013), names from OpenNGC (CC BY-SA 4.0) and cluster positions from SIMBAD. Matter density and flows: the 2M++ reconstruction of Carrick et al. (2015). Full citations and licenses are in [DATA.md](DATA.md).

This research has made use of the VizieR catalogue access tool and the SIMBAD database, CDS, Strasbourg, France.

Visual inspiration: [100,000 Stars](https://stars.chromeexperiments.com/) and [The Cosmic Web](https://cosmicweb.kimalbrecht.com/) by Kim Albrecht. No code or assets come from either.

# FieldLab 3.0 PWA

Upload the contents of this folder to an HTTPS static host (GitHub Pages, Netlify, Cloudflare Pages). On Android Chrome, open the hosted URL and select **Install app** or **Add to Home screen**.

The service worker caches the app shell and icons after the first successful online visit. The application includes 2D scalar surfaces and gradients, a 3D scalar-field slice explorer, a vector-field explorer with divergence/curl diagnostics, heat-map contours, and a numerical Laplacian readout.

Numerical derivatives and sampled plots are approximations. The 3D scalar-field view is a slice `w=F(x,y,z0)`, not a full volume rendering.

# FieldLab 3.0 — Interactive Mathematics Laboratory

FieldLab is an educational app for exploring scalar fields, gradients, vector fields and differential operators. The release contains a Progressive Web App (PWA) and a native Android WebView project that bundles the same app locally.

## What's new in 2.0

- Refreshed responsive interface and improved touch-friendly layout.
- Preserved the original 2D scalar-field function editor, 3D surface, observation point, finite-difference gradient, directional derivative, zoom, pan and camera controls.
- Extended the expression parser to accept `z` as a third independent variable.
- Added a 3D scalar-field module. It plots a 2D slice `w = F(x,y,z0)` and evaluates the full 3D gradient at a chosen point. It is a slice visualization, not a volumetric renderer.
- Added a 3-component vector-field explorer with numerical divergence and curl at a sample point. The arrow plot shows the in-plane projection at the selected z-slice; the third component is included in the diagnostics.
- Added a heat map with numerical contour/level curves for the current 2D scalar field.
- Added a numerical Laplacian readout for the 2D scalar field.
- Added GitHub Actions workflow to build and publish a downloadable debug APK artifact.

## PWA publishing

Upload the **contents of the `pwa/` folder** to an HTTPS static host such as GitHub Pages, Netlify or Cloudflare Pages. Open the hosted URL in Android Chrome and choose **Install app** or **Add to Home screen**. The service worker caches the application shell for offline use after the first successful visit.

## Build Android APK automatically with GitHub Actions

1. Create a public or private GitHub repository.
2. Upload the contents of this project ZIP to the repository root, preserving `.github/` and `android/` folders.
3. Open **Actions** → **Build FieldLab Android APK**.
4. Choose **Run workflow**. A push changing Android project files also triggers the workflow.
5. When the run succeeds, open it and download the `FieldLab-2.0-debug-APK` artifact. Extract `app-debug.apk` and install it on Android.

The generated debug APK is suitable for testing and direct sharing. For a production release or Play Store distribution, create a signed release build and protect the signing key.

## Build with Android Studio

Open `android/FieldLabAndroid` in Android Studio with JDK 17 and Android SDK Platform 35. Build via **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Technical notes

The 2D and 3D derivative tools use central finite differences, not symbolic differentiation. Contours and surfaces are sampled numerically. Results can be inaccurate near discontinuities, singularities, cusps, or rapidly varying functions. Use finite, real-valued functions over the selected domain.


## FieldLab 3.0 update

FieldLab 3.0 adds a mobile swipe-out workspace drawer, refreshed responsive styling, clearer navigation, and synchronized PWA/Android web assets. The drawer links to the scalar-gradient workspace, 3D scalar-field slice, vector-field explorer, divergence/curl diagnostics, contour map, and Laplacian panel.

### Numerical-method review

- 2D and 3D gradients use central finite differences with a scale-aware step based on the cube root of machine precision.
- Divergence is computed as P_x + Q_y + R_z. Curl is computed as (R_y - Q_z, P_z - R_x, Q_x - P_y). The vector-field arrows show the xy projection at the selected z slice; divergence and curl are evaluated at (1, 1, z0).
- The 2D Laplacian uses the five-point central-difference stencil, with a step scaled to the coordinate/domain magnitude and the fourth root of machine precision.
- Directional derivative remains the dot product of the numerical gradient and the unit direction (cos θ, sin θ).
- These are numerical approximations, not symbolic derivatives. Results may be unreliable near discontinuities, singularities, non-smooth points, or when the sampling step is poorly suited to a rapidly varying function. Undefined/non-finite evaluations should be treated as undefined, not as physical zero.

### Visualization scope

The 3D scalar-field canvas displays a sampled 2D slice w = F(x,y,z0), not a full 3D volume rendering. The vector-field canvas displays the in-plane (P,Q) projection; R is used in the 3D divergence/curl calculation and to colour arrows. Contours and surfaces are sampled visual approximations.

### Verification status

The JavaScript parses successfully with Node.js syntax checking, and the source was checked for duplicate HTML IDs. Analytical benchmark identities for the derivative operators should be tested again in a browser with representative smooth fields before treating the app as scientifically validated. A successful GitHub Actions build verifies packaging/compilation, not numerical correctness or visual behaviour on every device.

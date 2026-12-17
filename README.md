# GND Prop Lab 1.0

Compare two FPV racing propellers on the same quad, explore how each blade loads up toward the tip, and test a design change before building a prototype.

GND Prop Lab runs in a modern browser. The interface is available in **English, Italian, and Simplified Chinese**. Ask the site owner for the shared password.

## Try your first comparison

1. Open **Compare** and select **5×3.7×3** for A and **GND** for B. Enter your quad’s mass, motor specifications, and battery settings.
2. In **Wind Tunnel**, start at **19,200 RPM** with an incoming airspeed of **10 m/s**. Under **Weather**, enter the temperature, relative humidity, and local station pressure at the track.
3. In **Pressure**, move the probe from **75% to 95%** of the blade radius. Watch where the pressure difference peaks and how it changes near the tip.
4. In **Analysis**, compare the props at the same RPM, then switch to equal thrust. The first comparison shows how much thrust each prop produces at a given speed. The second shows how much shaft power each needs to produce the same thrust.
5. Open **Results** for a pilot’s view of throttle response, acceleration out of corners, cornering speed, and top speed on the straight. Expand the details to inspect the estimates and calculation method.

## What you can explore

| Area | What you can do |
| --- | --- |
| Compare and Simulator | Estimate rotor response, quad acceleration, static thrust, and speed. |
| Wind Tunnel | Adjust RPM, airspeed, temperature, humidity, and pressure while watching the animated airflow. |
| Pressure and Analysis | Explore 80 radial bands and inspect estimated tip losses, circulation, blade bending, and twist. |
| Geometry and Database | Import CAD files, inspect blade sections, search profiles, and back up your personal collection. |
| 3D model / STP | Adjust pitch, chord, and blade sections. Compare the original and revised geometry, then export STEP or STL. |
| Redesign | Search automatically for changes to the built-in GND propeller that suit a chosen performance goal. Use the 3D viewer for manual revisions of other models. |
| Results | Read the flight comparison in plain language and export the underlying data as CSV. |

## Add a propeller

Version 1.0 separates the **GND Global** catalog from your **Personal** collection. GND Global includes the two reference propellers and any models added by the site owner. Personal stores your imported profiles, calculation meshes, and original files in the browser. Filter by collection or search by name, manufacturer, or revision.

### Import requirements

| Property | Supported input |
| --- | --- |
| File format | STEP, STP, or STL, up to 40 MB per file |
| Geometry | Closed, symmetric three-blade propeller |
| Diameter | 80–180 mm |
| Units and orientation | Millimeters, with the shaft parallel to the X, Y, or Z axis |
| Model layout | One propeller per STEP body or STL file |
| Material density | Defaults to 1.20 g/cm³. Adjust it to match your material. |

1. Open **Database → Choose file** and select your model.
2. Check the estimated mass, moment of inertia, and geometric pitch at 75% of the radius. Enter a name, manufacturer, and revision, then choose **Save profile**.
3. Select **Use A** or **Use B**, then **Compare A / B**.
4. Open **3D model / STP** to edit the geometry and save a variant. **Source** downloads the original file. The STEP and STL buttons export the revised geometry, even when the original view is active.

For another round of testing in Prop Lab, export **binary STL**. The triangulated STEP export can exceed the 40 MB import limit. Dense meshes may take several seconds to process and use substantial memory.

## How to interpret the results

The aerodynamic model uses an assumed airfoil polar. The pressure map shows the **pressure difference averaged across the blade chord** at each radial position. The animated airflow illustrates the modeled behavior. A higher pressure difference at one point near the tip alone cannot tell you which propeller produces more total thrust.

Check the estimates against bench measurements and flight data. The calculations do not establish blade strength or a safe RPM limit.

## Keep your work safe

**Before updating the site or changing the password**, use **Database → Back up JSON**. Keep the backup private and use **Restore JSON** in the new version. Version 0.9 backups restore profile measurements. Reimport the original CAD files to enable 3D editing for those profiles.

- The encrypted IndexedDB archive is specific to the device, browser, and encrypted release. Clearing site data or closing a private browsing session can erase it. Use one working tab and select **Lock** when finished.
- Personal backups include the original files for new imports. Catalog JSON contains the selected meshes and revision data. Both exports are unencrypted. Keep them out of the public repository.
- The site owner can use the private catalog tool to prepare a new release. Personal imports stay local unless you explicitly export and share them.

### Access model

The browser decrypts the application and bundled models locally using AES-256-GCM. It derives the key from the shared password using PBKDF2-HMAC-SHA256 with 1,000,000 iterations.

Anyone can download the encrypted page and attempt passwords offline. Anyone with the password can copy the decrypted contents. There are no individual accounts or per-user access controls. Changing the password leaves older copies accessible with their original password.

## Deploy on GitHub Pages

The public package is a static site with no build step.

1. Extract the GitHub Pages ZIP and place its contents at the root of the `main` branch. Keep `index.html`, `README.md`, `LICENSE`, `.nojekyll`, and the `licenses/` directory together.
2. In [GitHub Pages settings](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), choose **Deploy from a branch**, select **main** and **/ (root)**, then save.
3. Open the published HTTPS address in a current browser with Web Crypto and DecompressionStream support. Unlock the app and run the first comparison above.

**Keep the private administration kit, passwords, backups, and unpublished CAD files out of the repository.**

## License and dependencies

See [GNU GPL v3](LICENSE) and the [dependency notices](licenses/). After unlocking the application, open **Licenses and source** to inspect the code. The CAD reader uses [occt-import-js](https://github.com/kovacsv/occt-import-js) 0.0.23 and Open CASCADE.

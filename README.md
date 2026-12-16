# Parabol Hub (`parabol-tum.github.io`)

Zero-dependency landing portal for the **Parabol** GitHub Organization (`https://parabol-tum.github.io/`), unifying all TUM Garching interactive study studios:

- **IN2064 Machine Learning** → `https://parabol-tum.github.io/in2064/`
- **IN2346 Introduction to Deep Learning (I2DL)** → `https://parabol-tum.github.io/i2dl-exam-qa/`
- **IN2228 3D Computer Vision (3DCV)** → `https://parabol-tum.github.io/3dcv-exam-qa/`
- **FoFM Fundamentals of Foundation Models** → `https://parabol-tum.github.io/fofm-exam-qa/`

## Deploy in 60 seconds
1. Create the free GitHub Organization **`parabol-tum`** (upload `parabol-logo.svg` as avatar).
2. Create repo **`parabol-tum.github.io`** inside that Organization and push this folder (`index.html` + `favicon.svg`).
3. Enable **Settings → Pages → Source: Deploy from branch `main` / root**.
4. Create repo **`in2064`** inside `parabol-tum` and push `ml-exam-qa` (GitHub Actions deploys automatically to `/in2064/`).
5. Transfer your existing `i2dl-exam-qa` repo into `parabol-tum` (rename to `i2dl` if desired — GitHub auto-redirects old links!).
6. Add **`parabol-tum.github.io`** once in Firebase Console → Authentication → Settings → Authorized domains.

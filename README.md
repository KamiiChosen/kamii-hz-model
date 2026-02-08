# kamii-hz-model
# A Fixed-Parameter Phenomenological Model for H(z)

This repository provides a fixed-form phenomenological function for the Hubble
parameter H(z), intended for direct substitution using observational redshift data.

All parameters are fixed.  
No free fitting or auxiliary correction terms are introduced.

---

## Model Definition

The Hubble parameter is given by:

H(z, θ_z) =  
( H_min + (H0 − H_min) / (1 + α · ln(1 + z) + β · z + η) ) · cos(θ_z)

---

## Fixed Parameters

| Parameter | Value |
|---------|-------|
| H0      | 73.18925 |
| H_min  | 67.39142 |
| α (alpha) | 0.85097 |
| β (beta)  | 0.00487 |
| η (eta)   | −0.07938 |

Parameter values may be rounded to 5 decimal places for numerical convenience.

---

## Inputs

Only two inputs are required:

- z : redshift  
- θ_z : observation angle (in radians)

For line-of-sight observations, set θ_z = 0 (cos(θ_z) = 1).

All other parameters are fixed and should not be re-fitted.

---

## Files
- `hz_model.pdf`
- `hz_formula.txt`  
  Minimal substitution form of the model.

- `hz_python_example.txt`  
  Reference Python implementation.

---

## Usage Statement

This model is explicitly falsifiable.

If future observations show significant deviation without introducing new
parameters, the model should be discarded.

---

## License

MIT License.

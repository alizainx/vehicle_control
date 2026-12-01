# Vehicle Control — Engineering & Physics Guide (Lepthorn)

Ye document `vehicle_control` project ka complete technical reference hai. Is mein har Lepthorn module ke peeche ki **physics theory**, **formula derivation**, **units verification**, aur **code mapping** detail mein darj hai.

---

## Module 1: Vehicle Model & Aerodynamic Drag (`src/vehicle.lep`)

### 1.1 Vehicle State (`shape Vehicle`)

Kisi bhi waqt gaari ki physical state teen bunyadi variables se define hoti hai:

| Field | Symbol | Meaning | Standard SI Unit |
|---|---|---|---|
| `mass` | m | Gaari ka total mass (inertia) | kg |
| `speed` | v | Gaari ki mojooda raftar (velocity) | m/s |
| `position` | x | Reference point se tay shuda faasla | m |

```lepthorn
shape Vehicle
   mass: Number
   speed: Number
   position: Number
done()
```

> **Note:** Real simulation mein `mass`, `speed`, aur `position` ke units consistent rakhna zaroori hai (`kg`, `m/s`, `m`) taake Lepthorn ka unit checker compile-time par dimensional errors pakar sake.

---

### 1.2 Aerodynamic Drag (`make air_drag`)

#### Formula

```text
F_d = 0.5 × ρ × C_d × A × v²
```

#### Theory aur Derivation (Formula Kesa Bana?)

1. **Dynamic Pressure (q):**
   Fluid dynamics (Bernoulli's equation) ke mutabiq jab `v` speed se chalti hui gaari hawa ke saath takrati hai, to hawa ke rukne (stagnation) par uski kinetic energy per unit volume pressure mein badal jati hai:

   ```text
   q = 0.5 × ρ × v²
   ```

   Yahan `ρ` (rho) hawa ki volumetric density (`kg/m³`) hai.

2. **Frontal Area par Force:**
   Kyunke `Force = Pressure × Area`, gaari ke saamne wale cross-sectional area (`A`) par lagne wali ideal force:

   ```text
   F_ideal = q × A = 0.5 × ρ × A × v²
   ```

3. **Aerodynamic Shape Factor (C_d):**
   Asli gaari flat deewar nahi hoti — uski body design hawa ko side aur upar se guzarne deti hai. Is effect ko dimensionless **Drag Coefficient (`C_d`)** se multiply kiya jata hai (wind tunnel testing se nikala jata hai):
   * Flat wall: `C_d ≈ 1.0 – 1.2`
   * Truck / Bus: `C_d ≈ 0.6 – 0.8`
   * Normal Car (Sedan): `C_d ≈ 0.3`
   * Sports Car: `C_d ≈ 0.22 – 0.25`

4. **Final Drag Equation:**

   ```text
   F_d = 0.5 × ρ × C_d × A × v²
   ```

#### Variables aur Physical Meaning

| Code Variable | Symbol | Value Used | Unit | Description |
|---|---|---|---|---|
| `air_density` | ρ | 1.225 (sea level, 15 °C) ya 1.25 (~10 °C) | kg/m³ | Ek cubic meter hawa ka mass |
| `front_area` | A | 2.2 (`2.2m * 1m`) | m² | Gaari ka front cross-sectional area |
| `drag_number` | C_d | 0.3 | Dimensionless | Typical sedan car ka shape factor |
| `speed` | v | Variable | m/s | Gaari ki raftar (hawa ke muqable) |

#### Dimensional Analysis (Units Verification)

Force ka SI unit **Newton (N)** hota hai, jo `(kg · m) / s²` ke barabar hai:

```text
[kg / m³] × [1] × [m²] × [m / s]²
= (kg · m⁴) / (m³ · s²)
= (kg · m) / s²
= N (Newton)
```

> **Bug Caught & Fixed:** Agar `air_density` ko `1.25kg / 1m` likha jaye to unit `kg/m` ban jata hai, jis se final answer `N · m²` aata hai jo galat hai. Density hamesha **volume (`m³`)** par divide hoti hai: `1.225kg / (1m * 1m * 1m)`.

#### Numerical Example (`v = 40 m/s`, yani `144 km/h`)

* **Standard sea-level air (`ρ = 1.225 kg/m³`):**
  ```text
  F_d = 0.5 × 1.225 × 0.3 × 2.2 × 40²
      = 0.40425 × 1600
      = 646.8 N
  ```

* **Cool air (`ρ = 1.25 kg/m³`):**
  ```text
  F_d = 0.5 × 1.25 × 0.3 × 2.2 × 40²
      = 0.4125 × 1600
      = 660.0 N
  ```

**Speed ka Non-Linear Asar (`v²`):**
* `v = 20 m/s` par `F_d = 161.7 N`
* `v = 40 m/s` (2× speed) par `F_d = 646.8 N` (**4× drag**)

#### Verified Lepthorn Implementation

```lepthorn
(* The push of the air against the car *)

make air_drag(speed)
   ensure!
     air_density = 1.225kg / (1m * 1m * 1m)
     front_area = 2.2m * 1m
     drag_number = 0.3
     done(0.5 * air_density * drag_number * front_area * speed * speed)
done()
```

> **Future Edge Case (Reverse Motion):** Abhi `speed * speed` hamesha positive value deta hai (forward motion ke liye theek hai). Jab simulation mein gaari reverse (`v < 0`) ja sakegi, to drag ko motion ke opposite rakhne ke liye `speed * abs(speed)` use kiya jayega.

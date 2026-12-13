# Li-ion Cell SOC Estimation: Coulomb Counting, EKF and UKF

**Author:** Pankaj Das  
**Date:** 14 December 2026  
**Model:** `soc_coulomb_counting_battery.slx` (Simulink 26.2 (R2026b))

## 1. Objective

To estimate the state of charge (SOC) of a single Li-ion cell by three methods and to compare them against the SOC of a Simscape cell model, with current sensor bias and measurement noise included.

## 2. Model overview

![Top level model](report_assets/model_top.png)

A current profile drives a controlled current source in a series loop with the cell, a resistor and a current sensor. A voltage sensor measures the cell terminal voltage. Bias and noise are added to the sampled current and voltage before they reach the estimators.

**Sign convention:** current is positive during discharge.

### Load profile (one cycle)

| Time (s) | Current (A) | Condition |
|---|---|---|
| 0 to 600 | 3.0 | Discharge at 1C |
| 600 to 900 | 0 | Rest |
| 900 to 1500 | -1.5 | Charge at 0.5C |
| 1500 to 1800 | 0 | Rest |

## 3. Parameters

All values are held in the model workspace. They are placeholders and have not been characterised from a real cell or sensor.

| Variable | Value | Meaning |
|---|---|---|
| `Q_Ah` | 3 Ah | Cell capacity |
| `SOC0` | 0.9 | Initial SOC of the cell and of coulomb counting |
| `SOC0_ekf`, `SOC0_ukf` | 0.8, 0.8 | Initial estimate of the filters (deliberately wrong) |
| `eta_chg` | 0.99 | Charge efficiency used by the estimators |
| `R0_cell` | 0.03 ohm | Cell internal resistance |
| `R_load` | 0.1 ohm | Series resistor |
| `Ts` | 1 s | Estimator sample time |
| `I_bias` | 0.05 A | Current sensor bias |
| `I_noise_std` | 0.02 A | Current noise, standard deviation |
| `V_bias` | 0 V | Voltage sensor bias |
| `V_noise_std` | 0.005 V | Voltage noise, standard deviation |

### OCV table

| SOC | 0 | 0.1 | 0.25 | 0.5 | 0.75 | 0.9 | 1 |
|---|---|---|---|---|---|---|---|
| OCV (V) | 3.5057 | 3.566 | 3.6337 | 3.7127 | 3.9259 | 4.0777 | 4.1928 |

These are the default values of the Simscape block.

## 4. Assumptions

**Cell (Simscape Battery (Table-Based))**

- One cell, with no pack or cell to cell effects.
- No temperature dependence and no thermal model.
- No RC dynamics, hysteresis, self-discharge, capacity fade or ageing.
- Internal resistance is constant over SOC and is the same for charge and discharge.
- No charge efficiency loss is modelled in the cell, although the estimators apply `eta_chg`.

**Circuit and sensors**

- The current source is ideal, so the series resistor does not affect the current.
- Current and voltage are sampled together every `Ts`.
- Noise is white and Gaussian with fixed seeds, so runs are repeatable.
- Quantisation, delay and sensor saturation are not modelled.

**Solver**

- Variable-step solver with maximum step `Ts`. The estimators run in discrete time.

## 5. Estimators

### 5.1 Coulomb counting

$$SOC_{k+1} = SOC_k - \frac{\eta \, I_k \, T_s}{3600 \, Q}$$

The efficiency is 1 during discharge and `eta_chg` during charge. A forward Euler integrator accumulates the charge and is limited to the range 0 to 1.

![Coulomb counting subsystem](report_assets/coulomb_counting.png)

- **Strength:** simple and low in computation.
- **Weakness:** it cannot correct a wrong initial SOC, and current bias accumulates over time.

### 5.2 Measurement model used by both filters

$$V_k = OCV(SOC_k) - I_k R_0$$

Both filters have one state (SOC). They predict it by coulomb counting and correct it with the measured voltage.

| Tuning | Value |
|---|---|
| Process noise variance `Qn` | 1e-10 per step |
| Measurement noise variance `Rn` | (10 mV)^2 |
| Initial covariance | 0.01 |

These values were chosen by hand and have not been optimised.

### 5.3 Extended Kalman Filter (EKF)

The EKF linearises the OCV curve at the predicted SOC. The slope of the active table segment, H = dOCV/dSOC, sets the Kalman gain. A flatter curve gives a smaller correction for the same voltage error.

### 5.4 Unscented Kalman Filter (UKF)

The UKF does not use a derivative. It passes three sigma points through the model and computes the mean and covariance from the results. Settings: alpha = 1, beta = 2, kappa = 2.

## 6. Sensor models

Sensed value = true value + bias + noise.

![Current sensor](report_assets/current_sensor.png)

![Voltage sensor](report_assets/voltage_sensor.png)

## 7. Results

Errors are in percentage points of SOC relative to the Simscape cell. RMS and maximum values exclude the first 5 s. The 4 h case repeats the load profile eight times.

| Estimator | 30 min RMS | 30 min max | 30 min final | 4 h RMS | 4 h max | 4 h final |
|---|---|---|---|---|---|---|
| Coulomb counting | 0.53 | 0.93 | -0.93 | 4.20 | 7.29 | -7.29 |
| EKF | 0.14 | 0.25 | -0.25 | 0.72 | 1.14 | -0.85 |
| UKF | 0.14 | 0.25 | -0.25 | 0.72 | 1.14 | -0.85 |

![SOC estimation error](report_assets/soc_error.png)

**Observations**

- Coulomb counting drifts with time, mainly because the current bias is integrated.
- The EKF and UKF limit the drift by using voltage, but do not remove the effect of the bias.
- The EKF and UKF perform almost identically for this piecewise linear OCV curve.

## 8. Limitations

- The filters use the same OCV table and resistance as the simulated cell. This is a best case result.
- Only one load profile and one operating temperature were tested.
- Nothing has been validated against measured cell data.

## 9. Next steps

1. Add current bias as a second filter state.
2. Add RC dynamics to the cell and study the effect of model mismatch.
3. Use measured OCV, resistance and sensor data.
4. Test with drive cycle currents and several temperatures.

## Appendix A: EKF code

```matlab
function soc_ekf = ekf_soc(I, V, Q_Ah, eta_chg, Ts, R0_cell, SOC0_ekf, SOC_tab, OCV_tab)
% 1-state EKF. Current is positive on discharge.
persistent x P Iprev
Qn = 1e-10;        % process noise variance (SOC^2 per step)
Rn = (10e-3)^2;    % voltage measurement noise variance (V^2)
if isempty(x)
    x = SOC0_ekf; P = 0.1^2; Iprev = 0;
else
    % predict: coulomb counting
    eta = 1; if Iprev < 0, eta = eta_chg; end
    x = x - eta*Iprev*Ts/(3600*Q_Ah);
    P = P + Qn;
end
% correct: compare predicted and measured terminal voltage
k = 1;
while k < numel(SOC_tab)-1 && x > SOC_tab(k+1), k = k + 1; end
H = (OCV_tab(k+1)-OCV_tab(k))/(SOC_tab(k+1)-SOC_tab(k));   % dOCV/dSOC
Vhat = OCV_tab(k) + H*(x-SOC_tab(k)) - I*R0_cell;
K = P*H/(H*P*H + Rn);
x = min(max(x + K*(V - Vhat), 0), 1);
P = (1 - K*H)*P;
Iprev = I;
soc_ekf = x;
```

## Appendix B: UKF code

```matlab
function soc_ukf = ukf_soc(I, V, Q_Ah, eta_chg, Ts, R0_cell, SOC0_ukf, SOC_tab, OCV_tab)
% 1-state UKF. Current is positive on discharge.
persistent x P Iprev
Qn = 1e-10;        % process noise variance (same as EKF)
Rn = (10e-3)^2;    % voltage noise variance (same as EKF)
% unscented transform weights, n = 1
n = 1; alpha = 1; beta = 2; kappa = 2;
lambda = alpha^2*(n+kappa) - n;
Wm = [lambda 0.5 0.5]/(n+lambda);
Wc = Wm; Wc(1) = Wc(1) + 1 - alpha^2 + beta;
if isempty(x)
    x = SOC0_ukf; P = 0.1^2; Iprev = 0;
else
    % predict: push sigma points through coulomb counting
    s = sqrt((n+lambda)*P);
    X = [x, x+s, x-s];
    eta = 1; if Iprev < 0, eta = eta_chg; end
    X = X - eta*Iprev*Ts/(3600*Q_Ah);
    x = sum(Wm.*X);
    P = sum(Wc.*(X-x).^2) + Qn;
end
% correct: push sigma points through the voltage model (no Jacobian)
s = sqrt((n+lambda)*P);
X = [x, x+s, x-s];
Y = zeros(1,3);
for j = 1:3
    k = 1;
    while k < numel(SOC_tab)-1 && X(j) > SOC_tab(k+1), k = k + 1; end
    slope = (OCV_tab(k+1)-OCV_tab(k))/(SOC_tab(k+1)-SOC_tab(k));
    Y(j) = OCV_tab(k) + slope*(X(j)-SOC_tab(k)) - I*R0_cell;
end
yhat = sum(Wm.*Y);
Pyy = sum(Wc.*(Y-yhat).^2) + Rn;
Pxy = sum(Wc.*(X-x).*(Y-yhat));
K = Pxy/Pyy;
x = min(max(x + K*(V - yhat), 0), 1);
P = max(P - K*Pyy*K, 1e-12);
Iprev = I;
soc_ukf = x;
```

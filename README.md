# Li-ion Cell SOC Estimation

State of charge (SOC) estimation of a single Li-ion cell in Simulink, comparing coulomb counting, an Extended Kalman Filter (EKF) and an Unscented Kalman Filter (UKF) against a Simscape Battery cell model.

![Top level model](report_assets/model_top.png)

## Results

SOC error with current sensor bias (50 mA), current noise (20 mA) and voltage noise (5 mV):

| Estimator | 30 min RMS | 4 h RMS | 4 h final |
|---|---|---|---|
| Coulomb counting | 0.53 | 4.20 | -7.29 |
| EKF | 0.14 | 0.72 | -0.85 |
| UKF | 0.14 | 0.72 | -0.85 |

Values are in percentage points of SOC. The filters start at 80% SOC while the cell starts at 90%.

![SOC estimation error](report_assets/soc_error.png)

The EKF and UKF lines overlap because their errors are almost identical. The UKF is drawn dashed on top of the EKF.

## Files

| File | Description |
|---|---|
| `soc_coulomb_counting.slx` | Coulomb counting driven directly by a current profile |
| `soc_coulomb_counting_battery.slx` | Simscape cell, sensor models and the three estimators |
| `SOC_Estimation_Report.md` | [Full report](SOC_Estimation_Report.md): assumptions, parameters, methods and code |
| `report_assets/` | Diagrams and plots used in the documentation |

## Requirements

- MATLAB and Simulink (developed in R2026b)
- Simscape and Simscape Battery

## How to run

```matlab
out = sim('soc_coulomb_counting_battery');
y = out.yout;
figure; hold on; grid on
names = {'soc_true','soc_est','soc_ekf','soc_ukf'};
for k = 1:numel(names)
    s = y.get(names{k}).Values;
    plot(s.Time, s.Data)
end
legend(names, 'Interpreter', 'none')
xlabel('Time (s)'); ylabel('SOC')
```

This runs one 30 min load cycle. Parameters are stored in the model workspace.

To run the 4 h case, which repeats the load cycle eight times:

```matlab
base = [0 3; 600 0; 900 -1.5; 1500 0];
profile = [];
for c = 0:7
    profile = [profile; base(:,1) + 1800*c, base(:,2)];
end
profile = [profile; 14400 0];

mdl = 'soc_coulomb_counting_battery';
in = Simulink.SimulationInput(mdl);
in = in.setVariable('I_profile', profile, 'Workspace', mdl);
in = in.setModelParameter('StopTime', '14400');
out = sim(in);
```

Then plot `out.yout` in the same way as above.

## Limitations

The parameters are placeholders, and the filters use the same OCV curve and resistance as the simulated cell. The results are therefore a best case and have not been validated against measured data.

## Author

Pankaj Das

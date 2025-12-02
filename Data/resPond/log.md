# Especificaciones por modelo
todos los modelos fueron evaluados mediante la Time Series Cross Validation, ocupando 5 folds, una validación por horizonte {15 min, 30 min, 60 min}.
## ARIMAX2Args302
- p = 3
- d = 0
- q = 2
todas las variables fueron estandarizadas
- exogvar_1 = sin(hr)
- exogvar_2 = cos(hr)
- exogvar_3 = sin(w)
- exogvar_4 = sin(yr)
## ARIMA302
- p = 3
- d = 0
- q = 2
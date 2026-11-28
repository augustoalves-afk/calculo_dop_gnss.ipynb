# Cálculo de PDOP e GDOP em GNSS

Cálculo dos fatores de diluição da precisão (**PDOP** e **GDOP**) via Ajustamento Paramétrico (Método dos Mínimos Quadrados) utilizando derivação simbólica em Python.

## Modelo Matemático

* **Pseudodistância:** $\rho = \sqrt{(X_s - X_r)^2 + (Y_s - Y_r)^2 + (Z_s - Z_r)^2} + dt$
* **Matriz de Cofatores ($P = I$):** $Q = (A^T P A)^{-1}$
* **Índices DOP:**
  * $\text{PDOP} = \sqrt{Q_{11} + Q_{22} + Q_{33}}$
  * $\text{GDOP} = \sqrt{Q_{11} + Q_{22} + Q_{33} + Q_{44}}$

## Ferramentas

* Python 3 & SymPy
* Google Colab

## Uso

Abra `calculo_GDOP_PDOP.ipynb` diretamente no GitHub ou clique em **Open in Colab** para executar.

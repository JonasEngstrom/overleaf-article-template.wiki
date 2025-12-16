## gglot

### Subscripts in Axis Labels

```r
labs(
  x = expression(eGFR[adm]~"(mL/min/1.73 m"^2*")")
)

labs(
  y = expression(admission~eGFR[ratio]),
  x = expression(days~at~ICU)
)
```
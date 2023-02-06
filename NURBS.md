# NURBS

## 1. NURBS curve

The file nurbs.py implements an algorithm for NURBS curve with **_`Cox de Boor algorithm`_** (below).

```python
    def cox_de_boor(self, k, t, i, u):
        #k degre
        #t vecteur nodaux
        #index
        #point d'evaluation
        if k == 0:
            if t[i] <= u < t[i+1]:
                return 1
            else:
                return 0
        else:
            denom1 = t[i+k] - t[i]
            if denom1 == 0:
                c1 = 0
            else:
                c1 = (u - t[i]) / denom1 * self.cox_de_boor(k-1, t, i, u)
        
            denom2 = t[i+k+1] - t[i+1]
            if denom2 == 0:
                c2 = 0
            else:
                c2 = (t[i+k+1] - u) / denom2 * self.cox_de_boor(k-1, t, i+1, u)
        
            return c1 + c2

```

This function is very important ⚠️⚠️⚠️[(+)]WARNING[(+)]⚠️⚠️⚠️ .
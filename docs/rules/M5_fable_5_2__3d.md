# Claude Fable 5.2: 3d frozen rule

Rule ID: `M5_fable_5_2__3d`

Selected candidate: `3d_r3_k9`

Current paper SDRL-Rule: **false**

Policy SHA-256: `d08dbfa5773d8c208b2793e747841f9f7700443395e84609c56582ffb65f4238`

Original frozen-file SHA-256: `c5424a9a57044a306bb02a5ae95e6598398374eec43195fb07e2f0cec2f8af1a`

## Decision structure

Action 0 selects Pure; action 1 selects Residual. The snippets below transcribe the frozen conditions without changing thresholds. Feature names refer to the formula programs below or the base input schema.

```mermaid
flowchart TD
    n0{"arb_n_closing &gt;= 1"}
    n1{"arb_min_tca_active &gt; 9.0"}
    n2["Residual (1)"]
    n3{"arb_min_tca_active &lt; 1.9"}
    n4{"norm_diff &gt; 0.2"}
    n5{"pure_evade_threat &gt; 45"}
    n6["Pure (0)"]
    n7["Residual (1)"]
    n5 -->|True| n6
    n5 -->|False| n7
    n8["Pure (0)"]
    n4 -->|True| n5
    n4 -->|False| n8
    n9{"norm_diff &gt; 0.85"}
    n10["Pure (0)"]
    n11{"arb_minmiss_pn &gt; 450"}
    n12["Residual (1)"]
    n13{"arb_miss_adv_pn &gt;= 0"}
    n14["Residual (1)"]
    n15{"pm_dem_adv_pure &gt; 9"}
    n16["Pure (0)"]
    n17["Residual (1)"]
    n15 -->|True| n16
    n15 -->|False| n17
    n13 -->|True| n14
    n13 -->|False| n15
    n11 -->|True| n12
    n11 -->|False| n13
    n9 -->|True| n10
    n9 -->|False| n11
    n3 -->|True| n4
    n3 -->|False| n9
    n1 -->|True| n2
    n1 -->|False| n3
    n18["Residual (1)"]
    n0 -->|True| n1
    n0 -->|False| n18
```

```python
if arb_n_closing >= 1:
    if arb_min_tca_active > 9.0:
        return 1  # Residual (1)
    else:
        if arb_min_tca_active < 1.9:
            if norm_diff > 0.2:
                if pure_evade_threat > 45:
                    return 0  # Pure (0)
                else:
                    return 1  # Residual (1)
            else:
                return 0  # Pure (0)
        else:
            if norm_diff > 0.85:
                return 0  # Pure (0)
            else:
                if arb_minmiss_pn > 450:
                    return 1  # Residual (1)
                else:
                    if arb_miss_adv_pn >= 0:
                        return 1  # Residual (1)
                    else:
                        if pm_dem_adv_pure > 9:
                            return 0  # Pure (0)
                        else:
                            return 1  # Residual (1)
else:
    return 1  # Residual (1)
```

## Structure counts

```json
{
  "kind": "tree",
  "splits": 9,
  "leaves": 10,
  "depth": 7,
  "decision_features": 7
}
```

`decision_features` counts distinct features used in split/row conditions. It does not count all temporary variables, all defined programs, or raw-input dependencies.

## Complete custom feature definitions

Programs execute assignments in order and return the last assignment. A formula string returns its expression value. Definitions are preserved even if a frozen policy does not reference all of them. The runtime, rather than Python built-in eval, defines numeric behavior.

### `arb_min_tca_active`

```python
return minimum(where(p1_radial_velocity_scaled < 0, 10000*p1_distance_scaled/maximum(-400*p1_radial_velocity_scaled,1.0), 99), where(p2_radial_velocity_scaled < 0, 10000*p2_distance_scaled/maximum(-400*p2_radial_velocity_scaled,1.0), 99))
```

### `arb_minmiss_pn`

```python
th = theta_over_pi*pi
ps = psi_over_pi*pi
bx0 = -sin(th)*cos(ps)
by0 = cos(th)
bz0 = sin(th)*sin(ps)
bx1 = sin(ps)
bz1 = cos(ps)
axN = 100*(pn_residual_u0*bx0+pn_residual_u1*bx1)
ayN = 100*pn_residual_u0*by0
azN = 100*(pn_residual_u0*bz0+pn_residual_u1*bz1)
D1 = 10000*p1_distance_scaled
v1x = 400*p1_radial_velocity_scaled*p1_los_x+0.1*p1_los_rate_x_scaled*D1
v1y = 400*p1_radial_velocity_scaled*p1_los_y+0.1*p1_los_rate_y_scaled*D1
v1z = 400*p1_radial_velocity_scaled*p1_los_z+0.1*p1_los_rate_z_scaled*D1
t1 = clip(-(D1*400*p1_radial_velocity_scaled)/maximum(v1x**2+v1y**2+v1z**2,1.0),0,60)
tm1 = minimum(t1,2.0)
k1 = 0.5*tm1**2+tm1*(t1-tm1)
r1x = D1*p1_los_x+v1x*t1
r1y = D1*p1_los_y+v1y*t1
r1z = D1*p1_los_z+v1z*t1
m1N = sqrt((r1x-axN*k1)**2+(r1y-ayN*k1)**2+(r1z-azN*k1)**2)
D2 = 10000*p2_distance_scaled
v2x = 400*p2_radial_velocity_scaled*p2_los_x+0.1*p2_los_rate_x_scaled*D2
v2y = 400*p2_radial_velocity_scaled*p2_los_y+0.1*p2_los_rate_y_scaled*D2
v2z = 400*p2_radial_velocity_scaled*p2_los_z+0.1*p2_los_rate_z_scaled*D2
t2 = clip(-(D2*400*p2_radial_velocity_scaled)/maximum(v2x**2+v2y**2+v2z**2,1.0),0,60)
tm2 = minimum(t2,2.0)
k2 = 0.5*tm2**2+tm2*(t2-tm2)
r2x = D2*p2_los_x+v2x*t2
r2y = D2*p2_los_y+v2y*t2
r2z = D2*p2_los_z+v2z*t2
m2N = sqrt((r2x-axN*k2)**2+(r2y-ayN*k2)**2+(r2z-azN*k2)**2)
mN = minimum(m1N,m2N)
return mN
```

### `arb_miss_adv_pn`

```python
th = theta_over_pi*pi
ps = psi_over_pi*pi
bx0 = -sin(th)*cos(ps)
by0 = cos(th)
bz0 = sin(th)*sin(ps)
bx1 = sin(ps)
bz1 = cos(ps)
axU = 100*(pure_u0*bx0+pure_u1*bx1)
ayU = 100*pure_u0*by0
azU = 100*(pure_u0*bz0+pure_u1*bz1)
axN = 100*(pn_residual_u0*bx0+pn_residual_u1*bx1)
ayN = 100*pn_residual_u0*by0
azN = 100*(pn_residual_u0*bz0+pn_residual_u1*bz1)
D1 = 10000*p1_distance_scaled
v1x = 400*p1_radial_velocity_scaled*p1_los_x+0.1*p1_los_rate_x_scaled*D1
v1y = 400*p1_radial_velocity_scaled*p1_los_y+0.1*p1_los_rate_y_scaled*D1
v1z = 400*p1_radial_velocity_scaled*p1_los_z+0.1*p1_los_rate_z_scaled*D1
t1 = clip(-(D1*400*p1_radial_velocity_scaled)/maximum(v1x**2+v1y**2+v1z**2,1.0),0,60)
tm1 = minimum(t1,2.0)
k1 = 0.5*tm1**2+tm1*(t1-tm1)
r1x = D1*p1_los_x+v1x*t1
r1y = D1*p1_los_y+v1y*t1
r1z = D1*p1_los_z+v1z*t1
m1U = sqrt((r1x-axU*k1)**2+(r1y-ayU*k1)**2+(r1z-azU*k1)**2)
m1N = sqrt((r1x-axN*k1)**2+(r1y-ayN*k1)**2+(r1z-azN*k1)**2)
D2 = 10000*p2_distance_scaled
v2x = 400*p2_radial_velocity_scaled*p2_los_x+0.1*p2_los_rate_x_scaled*D2
v2y = 400*p2_radial_velocity_scaled*p2_los_y+0.1*p2_los_rate_y_scaled*D2
v2z = 400*p2_radial_velocity_scaled*p2_los_z+0.1*p2_los_rate_z_scaled*D2
t2 = clip(-(D2*400*p2_radial_velocity_scaled)/maximum(v2x**2+v2y**2+v2z**2,1.0),0,60)
tm2 = minimum(t2,2.0)
k2 = 0.5*tm2**2+tm2*(t2-tm2)
r2x = D2*p2_los_x+v2x*t2
r2y = D2*p2_los_y+v2y*t2
r2z = D2*p2_los_z+v2z*t2
m2U = sqrt((r2x-axU*k2)**2+(r2y-ayU*k2)**2+(r2z-azU*k2)**2)
m2N = sqrt((r2x-axN*k2)**2+(r2y-ayN*k2)**2+(r2z-azN*k2)**2)
adv = minimum(m1N,m2N)-minimum(m1U,m2U)
return adv
```

### `arb_n_closing`

```python
return where(p1_radial_velocity_scaled < 0, 1, 0) + where(p2_radial_velocity_scaled < 0, 1, 0)
```

### `norm_diff`

```python
return pure_norm - pn_residual_norm
```

### `pm_dem_adv_pure`

```python
th = theta_over_pi*pi
ps = psi_over_pi*pi
bx0 = -sin(th)*cos(ps)
by0 = cos(th)
bz0 = sin(th)*sin(ps)
bx1 = sin(ps)
bz1 = cos(ps)
ax = 100*(pure_u0*bx0+pure_u1*bx1)
ay = 100*pure_u0*by0
az = 100*(pure_u0*bz0+pure_u1*bz1)
nx = 100*(pn_residual_u0*bx0+pn_residual_u1*bx1)
ny = 100*pn_residual_u0*by0
nz = 100*(pn_residual_u0*bz0+pn_residual_u1*bz1)
D1 = 10000*p1_distance_scaled
v1x = 400*p1_radial_velocity_scaled*p1_los_x+0.1*p1_los_rate_x_scaled*D1
v1y = 400*p1_radial_velocity_scaled*p1_los_y+0.1*p1_los_rate_y_scaled*D1
v1z = 400*p1_radial_velocity_scaled*p1_los_z+0.1*p1_los_rate_z_scaled*D1
t1 = clip(-(D1*400*p1_radial_velocity_scaled)/maximum(v1x**2+v1y**2+v1z**2,1.0),0,60)
tm1 = minimum(t1,2.0)
k1 = 0.5*tm1**2+tm1*(t1-tm1)
r1x = D1*p1_los_x+v1x*t1
r1y = D1*p1_los_y+v1y*t1
r1z = D1*p1_los_z+v1z*t1
m1U = sqrt((r1x-ax*k1)**2+(r1y-ay*k1)**2+(r1z-az*k1)**2)
m1N = sqrt((r1x-nx*k1)**2+(r1y-ny*k1)**2+(r1z-nz*k1)**2)
q1U = where(p1_radial_velocity_scaled<0, 2*maximum(m1U-80,0)/maximum(t1,0.5)**2, 300)
q1N = where(p1_radial_velocity_scaled<0, 2*maximum(m1N-80,0)/maximum(t1,0.5)**2, 300)
D2 = 10000*p2_distance_scaled
v2x = 400*p2_radial_velocity_scaled*p2_los_x+0.1*p2_los_rate_x_scaled*D2
v2y = 400*p2_radial_velocity_scaled*p2_los_y+0.1*p2_los_rate_y_scaled*D2
v2z = 400*p2_radial_velocity_scaled*p2_los_z+0.1*p2_los_rate_z_scaled*D2
t2 = clip(-(D2*400*p2_radial_velocity_scaled)/maximum(v2x**2+v2y**2+v2z**2,1.0),0,60)
tm2 = minimum(t2,2.0)
k2 = 0.5*tm2**2+tm2*(t2-tm2)
r2x = D2*p2_los_x+v2x*t2
r2y = D2*p2_los_y+v2y*t2
r2z = D2*p2_los_z+v2z*t2
m2U = sqrt((r2x-ax*k2)**2+(r2y-ay*k2)**2+(r2z-az*k2)**2)
m2N = sqrt((r2x-nx*k2)**2+(r2y-ny*k2)**2+(r2z-nz*k2)**2)
q2U = where(p2_radial_velocity_scaled<0, 2*maximum(m2U-80,0)/maximum(t2,0.5)**2, 300)
q2N = where(p2_radial_velocity_scaled<0, 2*maximum(m2N-80,0)/maximum(t2,0.5)**2, 300)
out = minimum(minimum(q1U,q2U),300)-minimum(minimum(q1N,q2N),300)
return out
```

### `pure_evade_threat`

```python
th = theta_over_pi*pi
ps = psi_over_pi*pi
dax = 100*pure_u0*(-sin(th)*cos(ps))+100*pure_u1*sin(ps)
day = 100*pure_u0*cos(th)
daz = 100*pure_u0*sin(th)*sin(ps)+100*pure_u1*cos(ps)
d = 10000*p1_distance_scaled
vr = 400*p1_radial_velocity_scaled
vx = vr*p1_los_x+0.1*p1_los_rate_x_scaled*d
vy = vr*p1_los_y+0.1*p1_los_rate_y_scaled*d
vz = vr*p1_los_z+0.1*p1_los_rate_z_scaled*d
t = where(vr<0, -(d*vr)/(vx*vx+vy*vy+vz*vz+1e-6), 60)
mx = d*p1_los_x+vx*minimum(t,59)
my = d*p1_los_y+vy*minimum(t,59)
mz = d*p1_los_z+vz*minimum(t,59)
a1 = -(dax*mx+day*my+daz*mz)/(sqrt(mx*mx+my*my+mz*mz)+1e-6)
e = 10000*p2_distance_scaled
wr = 400*p2_radial_velocity_scaled
wx = wr*p2_los_x+0.1*p2_los_rate_x_scaled*e
wy = wr*p2_los_y+0.1*p2_los_rate_y_scaled*e
wz = wr*p2_los_z+0.1*p2_los_rate_z_scaled*e
s = where(wr<0, -(e*wr)/(wx*wx+wy*wy+wz*wz+1e-6), 60)
nx = e*p2_los_x+wx*minimum(s,59)
ny = e*p2_los_y+wy*minimum(s,59)
nz = e*p2_los_z+wz*minimum(s,59)
a2 = -(dax*nx+day*ny+daz*nz)/(sqrt(nx*nx+ny*ny+nz*nz)+1e-6)
adv = where(minimum(t,s)>=60, 0, where(t<=s, a1, a2))
return adv
```

## Sources

- [Exact individual JSON](../../rules/M5_fable_5_2__3d.json)
- [Original frozen file](../../frozen/M5_fable_5_2/frozen.json)
- [Input schema and numeric behavior](../input_schema.md)
- [Python reference runtime](../../runtime/rule_runtime.py)

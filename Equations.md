# Main considerations

In the optical propagation calculations we describe evolution of electromagnetic field from a state defined at some time and space region to another state, that this field takes after some time and in a different space region.

This problem can be described by the _Maxwell equations_:

```math
\begin{aligned}
 & \nabla \times \mathbf{E} = - \partial_t \mathbf{B}\,,\\
 & \nabla \times \mathbf{H} = \partial_t \mathbf{D} + \mathbf{J}\,,\\
 & \nabla \mathbf{D} = \rho\,,\\
 & \nabla  \mathbf{B} =0\,,
\end{aligned}
```

accompanied by the _constitutive equations_

```math
\begin{aligned}
 & \mathbf{D}  = \epsilon_0 \mathbf{E} + \mathbf{P} \,,\\
 & \mathbf{H}  = \cfrac{1}{\mu_0} \mathbf{B} - \mathbf{M} \,.
\end{aligned}
```

In the following we will assume that all charges of the system are free, i.e. $\epsilon_0$ and $\mu_0$ are the electric permittivity and magnetic permeability of vacuum. Moreover, at the current stage of development we will only consider **plasma** processes and discard the polarization and magentization of the media, thus setting $\mathbf{P}=0$ and $\mathbf{M}=0$.
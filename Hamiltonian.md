The Hamiltonian is a representaition of a system depicting the enrgies of its various components through momentum and position

The full system energy is simply the sum of its components:
$$
H = \sum\frac{p^{2}}{2m}+ \sum\limits{V(x)}
$$
where V(x) is potential energy (think pairwise gravitational energy between all particles)
Now differentiating H wrt to p:
$$
\frac{\partial H}{\partial p} = \frac{p}{m} = \frac{dx}{dt} [\because velocity]
$$
Also differentiate wrt to x:
$$
\frac{\partial H}{\partial x} = \frac{\partial V}{\partial x} = -F \space\space\space[\because V \space was \space Gravitational \space potential]
$$
$$
= \frac{dp}{dt}
$$



If we choose a function Z of the position and momentum variables here its time dependence can be computed by the chain rule as

![](https://ocw.mit.edu/ans7870/18/18.013a/textbook/HTML/chapter16/equations/sections_eqn18.gif)

Substituting Hamilton's equations here we get

![](https://ocw.mit.edu/ans7870/18/18.013a/textbook/HTML/chapter16/equations/sections_eqn19.gif)

The somewhat ugly last two terms here are called **"the Poisson Bracket"** of Z and H, and written as {Z, H}, so that we have

![](https://ocw.mit.edu/ans7870/18/18.013a/textbook/HTML/chapter16/equations/sections_eqn20.gif)

---

Topics: [[Physics]]
Reference: https://ocw.mit.edu/ans7870/18/18.013a/textbook/HTML/chapter16/section03.html
Type: #atom
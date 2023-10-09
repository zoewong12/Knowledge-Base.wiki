## Limit
### Definition of Limit
$L$ is said to be the limit of $f(x)$ as $x$ approaches $c$, written as:

&emsp;&emsp;&emsp;&emsp; $\lim\limits_{x\to c}f(x)=L$

> if $f(x)$ becomes __arbitrarily close__ to $L$ as $x$ is sufficiently close to $c$ from __both sides__, without actually letting<sup>[1](#a1)</sup> $x=c$.

> if for every __neighborhood__ $V$ of $L$, there exists a __deleted neighborhood__ $U$<sup>[2](#a2)</sup> of $c$ such that $f$ maps $U$ onto $V$. 

> $\Longleftrightarrow \ \ \ \ \forall \ \epsilon>0, \ \ \exists \ \delta>0 \ \ \ \ \ni \ \ \ \ 0<|x-c|<\delta \ \ \Rightarrow \ \ |f(x)-L|<\epsilon$

![](https://github.com/zoewong12/Physical-Sciences/blob/main/resources/Definition%20of%20Limit.png)

### Squeeze Theorem
Let  
&emsp;&emsp;&emsp;&emsp; $I$ be an open interval containing the point $c$, and 

&emsp;&emsp;&emsp;&emsp; $f$, $g$, and $h$ be functions defined on $I$, except possibly at $c$ itself.

If &nbsp;&nbsp; $\forall x \in I, x\neq c$,

&emsp;&emsp;&emsp;&emsp; $g(x)\le f(x)\le h(x)$, &nbsp;&nbsp;&nbsp;&nbsp; and

&emsp;&emsp;&emsp;&emsp; $\lim\limits_{x\to c}g(x)=L=\lim\limits_{x\to c}h(x)$

Then  
&emsp;&emsp;&emsp;&emsp; $\lim\limits_{x\to c}f(x)=L$


## Continuity
### Definition of Continuity
A function $f(x)$ is said to be __continuous__ at some point $c$ of its __domain__ if

&emsp;&emsp;&emsp;&emsp; $\lim\limits_{x\to c}f(x)=f(c)$

### Types of Discontinuity

||Type|Limit|Characteristics|Function Value|Example|
|---|:---|:---|---|:---|:---|
|![](https://github.com/zoewong12/Physical-Sciences/blob/main/resources/Hole%20Discontinuity.gif)|__Hole__|Removable|Exists|Defined or Undef.|$g(x)=\dfrac{x^2-1}{x-1}$|
|![](https://github.com/zoewong12/Physical-Sciences/blob/main/resources/Jump%20Discontinuity.gif)|__Jump__|Step|DNE|Defined or Undef.|$f(x)=\left\lfloor x-1\right\rfloor$<br/>$g(x)=x+2 (\forall x\le-1) \text{   or   } x^2-1 (\forall x\gt -1)$|
|![](https://github.com/zoewong12/Physical-Sciences/blob/main/resources/Converging%20Infinite%20Discontinuity.gif)|__Same Dir Infinite__|Vertical Asymptote|Exists|Undef.|$f(x)=\dfrac{1}{(x-1)^2}$|
|![](https://github.com/zoewong12/Physical-Sciences/blob/main/resources/Diverging%20Infinite%20Discontinuity.gif)|__Opposite Dir Infinite__|Vertical Asymptote|DNE|Undef.|$f(x)=\dfrac{1}{x-1}$|
|![](https://github.com/zoewong12/Physical-Sciences/blob/main/resources/Essential%20Discontinuity.gif)|__Essential__|Oscillating|DNE|Undef.|$g(x)=\sin\(\dfrac{1}{x}\)$|
|![](https://github.com/zoewong12/Physical-Sciences/blob/main/resources/Pathological%20Discontinuity.gif)|__Pathological__<sup>[3](#a3)</sup>||DNE|Undef.|$g(x)=x (x \text{ is rational}) \text{   or   } 2 (\text{else})$|

### Intermediate Value Theorem (IVT)
If $f$ is __continuous__ on the __closed interval__ $[a,b]$ and $k$ is any number __between $f(a)$ and $f(b)$__, that is

&emsp;&emsp;&emsp;&emsp; $\min(f(a),f(b)) < k < \max(f(a),f(b))$

then

&emsp;&emsp;&emsp;&emsp; $\exists \ c\in(a,b) \ \ \ \ \ni \ \ \ \ f(c)=k$

> Suppose that a girl was 5 feet tall on her 13th birthday and 5'7" tall on her 14th birthday. IVT guarantees there __exists a time__ such that her height was __exactly 5'3"__ because human growth is __continuous__ and not abruptly change from one value to another.

|Question Sample||
|:---|:---|
|Explain why the function $f(x)=\dfrac{1}{16}x^4-x^3+3$ has a zero in the interval [1,2].|Zero $\rightarrow f(c)=0$|
|For the function $g(x)=x^3-x^2+x$, show that there is a $c$ on the interval [2,3] such that $g(c)=10$.||

__Response Framework__
> Since $g(x)$ is continuous on [2,3],  
> &nbsp;&nbsp;&nbsp;&nbsp; $g(2)=6$, and  
> &nbsp;&nbsp;&nbsp;&nbsp; $g(3)=21$,  
> By IVT,  
> &nbsp;&nbsp;&nbsp;&nbsp; there must be some value $x=c$ on (2,3)  
> &nbsp;&nbsp;&nbsp;&nbsp; such that $g(c)=10$.     

### References
* [Tamalpais Union - Honors Precalculus - Section 14.3 - One-Sided Limits & Continuity](https://www.tamdistrict.org/cms/lib/CA01000875/Centricity/Domain/348/HPC%20Ch%2014%20Sec%203%20NOTE%20TEMPLATE%20one%20sided%20limits%20and%20continuity.pdf)

<sup><b><a name="a1">1</a></b></sup> [Paul's Online Notes - Section 2.2 - The Limit](https://tutorial.math.lamar.edu/Classes/CalcI/TheLimit.aspx)<br/>
<sup><b><a name="a2">2</a></b></sup> [Paul L. Bailey - Calculus AB Definitions](https://plbailey79.github.io/portal/harc/z17/TCalABx05_Definitions.pdf)<br/>
<sup><b><a name="a3">3</a></b></sup> [Milefoot - Continuity and Discontinuity](http://www.milefoot.com/math/calculus/limits/Continuity06.htm)<br/>
## Limit
### Definition of Limit
$L$ is said to be the limit of $f(x)$ as $x$ approaches $c$, written as:

&emsp;&emsp;&emsp;&emsp; $\lim\limits_{x\to c}f(x)=L$

> if $f(x)$ becomes __arbitrarily close__ to $L$ as $x$ is sufficiently close to $c$ from __both sides__, without actually letting<sup>[1](#a1)</sup> $x=c$.

> if for every __neighborhood__ $V$ of $L$, there exists a __deleted neighborhood__ $U$<sup>[2](#a2)</sup> of $c$ such that $f$ maps $U$ onto $V$. 

> $\Longleftrightarrow \ \ \ \ \forall \ \epsilon>0, \ \ \exists \ \delta>0 \ \ \ \ \ni \ \ \ \ 0<|x-c|<\delta \ \ \Rightarrow \ \ |f(x)-L|<\epsilon$

![](https://github.com/zoewong12/Physical-Sciences/blob/main/resources/Definition%20of%20Limit.png)

## Continuity
### Intermediate Value Theorem (IVT)
If $f$ is __continuous__ on the __closed interval__ $[a,b]$ and $k$ is any number __between $f(a)$ and $f(b)$__, that is

&emsp;&emsp;&emsp;&emsp; $\min(f(a),f(b)) < k < \max(f(a),f(b))$

then

&emsp;&emsp;&emsp;&emsp; $\exists \ c\in(a,b) \ \ \ \ \ni \ \ \ \ f(c)=k$

> Suppose that a girl was 5 feet tall on her 13th birthday and 5'7" tall on her 14th birthday. IVT guarantees there __exists a time__ such that her height was __exactly 5'3"__ because human growth is __continuous__ and not abruptly change from one value to another.

### References
* [Tamalpais Union - Honors Precalculus - Section 14.3 - One-Sided Limits & Continuity](https://www.tamdistrict.org/cms/lib/CA01000875/Centricity/Domain/348/HPC%20Ch%2014%20Sec%203%20NOTE%20TEMPLATE%20one%20sided%20limits%20and%20continuity.pdf)

<sup><b><a name="a1">1</a></b></sup> [Paul's Online Notes - Section 2.2 - The Limit](https://tutorial.math.lamar.edu/Classes/CalcI/TheLimit.aspx)<br/>
<sup><b><a name="a2">2</a></b></sup> [Paul L. Bailey - Calculus AB Definitions](https://plbailey79.github.io/portal/harc/z17/TCalABx05_Definitions.pdf)<br/>
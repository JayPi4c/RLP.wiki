# Mathematik


## Binomial-Koeffizienzten

<img src="http://latex.codecogs.com/gif.latex?P^n_w(X=a)={n\choose a}*w^a*(1-w)^{n-a}" border="0"/><br>
Jetzt versuchen wir mal für w  p einzusetzten und für a k:<br>
<img src="http://latex.codecogs.com/gif.latex?P^n_p(X=k)={n\choose k}*p^k*(1-p)^{n-k}" border="0"/><br>
Das sieht ja schon mal gut aus. Was passiert nun, wenn wir stattdessen 1-p und n-k einsetzten für w und a?<br>
<img src="http://latex.codecogs.com/gif.latex?P^n_{1-p}(X=n-k)={n\choose n-k}*(1-p)^{n-k}*(1-(1-p))^{n-(n-k)}" border="0"/><br>
Das können wir nun vereinfachen und erhalten:<br>
<img src="http://latex.codecogs.com/gif.latex?P^n_{1-p}(X=n-k)={n\choose k}*(1-p)^{n-k}*p^k" border="0"/><br>
Und da in einem Produkt die Reihenfolge der Faktoren keine Rolle spielt können wir nun ohne Probleme sagen:<br>
<img src="http://latex.codecogs.com/gif.latex?P^n_{1-p}(X=n-k)={n\choose k}*(1-p)^{n-k}*p^k=P^n_p(X=k)" border="0"/><br>




## Kreis in Stamm

Wir haben gegeben einen Kreis mit dem Durchmesser <img src="http://latex.codecogs.com/gif.latex?d=0.75" border="0"/>. Daraus folgt ohne große Probleme <img src="http://latex.codecogs.com/gif.latex?d/2=r=0.375" border="0"/>.

Wir wissen, dass der Stamm ein Kreis ist. Um jetzt Koordinaten darauf berechnen zu können ist es hilfreich, diesen als Funktion darzustellen. Der einfachheitshalber ist es schneller gemacht, nur einen Halbkreis zu machen. Das ist aber kein Problem, weil man das schnell an a und b anpassen kann:

Um einen Punkt auf einen Kreis zu berechnen, kann man den Satz des Pythagoras verwenden:
<img src="http://latex.codecogs.com/gif.latex?a^2+b^2=c^2" border="0"/><br>
In unserem Fall können wir die Funktion umschreiben in:<br>
<img src="http://latex.codecogs.com/gif.latex?r=\sqrt{x^2+y^2}" border="0"/><br>
nach einigen umformen kommen wir dann auf:<br>
<img src="http://latex.codecogs.com/gif.latex?f_r(x)=y=\sqrt{r^2-x^2}" border="0"/><br>

![Kreis](https://user-images.githubusercontent.com/32594337/77536293-69f77500-6e9c-11ea-9495-e878628ac742.png)<br>


Diese Funktion gibt uns jetzt also für jedes x einen y-Wert, der auf dem Kreis liegt. Da der Mittelpunkt des Kreises auf dem Ursprung liegt, muss man noch im Hinterkopf behalten, dass <img src="http://latex.codecogs.com/gif.latex?a=2x" border="0"/> und <img src="http://latex.codecogs.com/gif.latex?b=2f_r(x)" border="0"/> definiert ist.

Wenn wir das nun in die Funktion einsetzten, die die Tragfähigkeit ermittelt, dann erhalten wir:<br>
<img src="http://latex.codecogs.com/gif.latex?T_r(x)=a*b^2=2x*(2f_r(x))^2=2x*(2\sqrt{r^2-x^2})^2" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow 2x*(4*(r^2-x^2))" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow 2x(4r^2-4x^2)" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow 8xr^2-8x^3" border="0"/><br>

Um hier nun den Hochpunkt zu ermitteln müssen wir <img src="http://latex.codecogs.com/gif.latex?T_r(x)" border="0"/> noch ableiten:

<img src="http://latex.codecogs.com/gif.latex?T'_r(x)=8r^2-24x^2" border="0"/><br>

Das jetzt = 0 setzten:

<img src="http://latex.codecogs.com/gif.latex?T'_r(x)=0=8r^2-24x^2" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow 8r^2=24x^2" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow x=\frac{r}{\sqrt{3}}" border="0"/><br>
![Ableitung und Nullstelle](https://user-images.githubusercontent.com/32594337/77537326-2b62ba00-6e9e-11ea-9891-98de35e207ee.png)<br>

Diesen Wert können wir nun in die Anfangsfunktion <img src="http://latex.codecogs.com/gif.latex?T_r(x)" border="0"/> einsetzen:<br>
<img src="http://latex.codecogs.com/gif.latex?T_r\left(\frac{r}{\sqrt{3}}\right) =\frac{8r^3}{\sqrt{3}}-8\left(\frac{r}{\sqrt{3}}\right)^3" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow\frac{8r^3}{\sqrt{3}}-\frac{8r^3}{3\sqrt{3}}" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow 16\frac{r^3}{3\sqrt{3}}" border="0"/><br>

![Hochpunkt](https://user-images.githubusercontent.com/32594337/77537357-3e758a00-6e9e-11ea-8071-48ce89550fba.png)<br>


Also, was können wir jetzt damit anfangen? Diese Formel ermöglicht uns für jeden Radius die entsprechende Tragkraft zu berechnen. Setzten wir also den anfänglichen Durchmesser bzw. den Radius ein, so erhalten wir:<br>
<img src="http://latex.codecogs.com/gif.latex?\Rightarrow 16\frac{0.375^3}{3\sqrt{3}}\approx 0.16238" border="0"/><br>

Auf GeoGebra kannst du das ganze nochmal selbst genauer inspizieren: [Sketch](https://www.geogebra.org/classic/sxcnex4t)
### Optional

<img src="http://latex.codecogs.com/gif.latex?f\left(\frac{r}{\sqrt{3}}\right)= \sqrt{r^2-\left(\frac{r}{\sqrt{3}}\right)^2}" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow \sqrt{r^2-\frac{r^2}{3}}" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow \sqrt{\frac{2r^2}{3}}" border="0"/><br>
<img src="http://latex.codecogs.com/gif.latex?\Leftrightarrow \sqrt{2}\frac{r}{\sqrt{3}}" border="0"/><br>

Das heißt für uns, dass der Punkt im ersten Quadrant bei <br>
<img src="http://latex.codecogs.com/gif.latex?P\left(\frac{r}{\sqrt{3}}\middle|\sqrt{2}\frac{r}{\sqrt{3}}\right)" border="0"/><br>
Da wir uns nun 
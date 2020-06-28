# I-care
Child safety education & tracking application using intuitive visualization technology based on image recognition

## Youtube
https://youtu.be/JGGEoql6xys

## Motivation
As recently children became Digitization, the edutech(education + technology) market is growing. To increase the interest of children, the application use intuitive visualization. And the application make possible parent can tracking children's status. So that the application can help education and care.

## Proposed Method
![program architecture](https://postfiles.pstatic.net/MjAyMDA2MDRfMTAz/MDAxNTkxMjU1MzQxNjE5.VAQVbUGg7S2q3j7BY41eJfV3k4vCPHcYQtMQHaT9SsQg.wmJqQC_oO0v962YTske2ysa7lwOJIEcKhZlSJwvrZl0g.PNG.lys984prms/%EC%A0%9C%EC%95%88%ED%95%98%EB%8A%94_%EB%B0%A9%EB%B2%951.png?type=w966)

### Tracking kid status
The wearable device sends sensor data to the application. The application classifies the data.
* Wearable device : LG G-watch Urbane
* Sensor : Acceleration sensor, Gyroscope sensor
* Implementation result
![](https://postfiles.pstatic.net/MjAyMDA2MDRfMTg4/MDAxNTkxMjU1MzQxNjA3.9uDAdEW0yXfG0Tr1FbS-8OfXBYn93jWxvHiyd1SEw1Qg.LmrScaTSwRyjpY7DpGGizFYwKgQHuEm9Y8ccGHltCj4g.PNG.lys984prms/%EB%8D%B0%EC%9D%B4%ED%84%B0_%ED%8A%B9%EC%A7%95_%EC%B6%94%EC%B6%9C_%EA%B2%B0%EA%B3%BC.png?type=w966)

* Process
![](https://postfiles.pstatic.net/MjAyMDA2MDRfMTgx/MDAxNTkxMjU1MzQxNjY4.SAjG5n_ktqsBSX2tIeykcinR0YJyW3geHNggC_ov_5gg.XOXeX5sk5BWEBrXQINWe2lV7IsGv9aelAg0iOkCQgbAg.PNG.lys984prms/%ED%96%89%EB%8F%99%EC%9D%B8%EC%8B%9D_%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4.png?type=w966)
| The wearable device sends 3-axis raw sensor data <br/>
| The application receives the data and removes noise using Butterworth Lowpass-filter.<br/>
| The irst-order features are calculated SVM(Signal Vector Magnitude) and the second-order feature is the first-order feature adjusted Butterworth lowpass filter.<br/>
| Using Linear, Quadratic Discriminant Analysis, the application tracks kid status.<br/>



### Safety guide
In real-time, the application detects an object and shows a dangerous situation by visualization.
* Implementation result
| Dataset : 64 hand pictures.<br/>
| Class : thumb, index finger, middle finger, ring finger, pinky, palm, hand, backhand<br/>
| Average loss : 3.6<br/>
![](https://postfiles.pstatic.net/MjAyMDA2MDRfMTY2/MDAxNTkxMjU2MzQwMjc1.qEWIF5YJe-5zSEVYTyhstk1ByVuCgChAU0AHyFAuEkAg.lWgTTGuL8eO8pshYZf90rfj83ASmLZZtJZ1JUvfzHQ4g.JPEG.lys984prms/loss.jpg?type=w966)
* Process
![](https://postfiles.pstatic.net/MjAyMDA2MDRfNzgg/MDAxNTkxMjU1MzQxNjUw.cyWxViCroOPLrMO4ndrxRVosYLNGNOlLSrFE3QbmgOkg.cQVfpric_xBFZ-3p-KdcW7tKyJx9necRlUCIHWQqo70g.PNG.lys984prms/%EB%AC%BC%EC%B2%B4%EC%9D%B8%EC%8B%9D.png?type=w966)
| The application has a trained model.<br/>
| The model detects objects in captured images from a camera video.<br/>
| Dangerous situations were drawn over the objects.<br/>



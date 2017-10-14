Welcome to the lab3 wiki!
Q1. Linear regression

import numpy as np
import matplotlib.pyplot as plt

x = [20,21,22,23,24,25,26,27,28,29]  # age
y = [3,3.5,2,5,7,6,4,7.6,9,10]#  monthly salary

fit = np.polyfit(x,y,1)  #plotyfit function calculates slope and intersection  
fit_fn = np.poly1d(fit)

print (fit)
print(fit_fn)

plt.plot(x,y, 'yo', x, fit_fn(x), '--k')
plt.xlim(17, 35)
plt.ylim(0, 15)
plt.show()


Q2.kmeans

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt


df = pd.DataFrame({
    'x': [42, 70, 28, 18, 29, 53, 24, 45, 45, 52, 51, 52, 55, 53, 55, 61, 64, 69, 72],
    'y': [69, 36, 40, 32, 64, 46, 55, 59, 63, 70, 66, 63, 58, 43, 14, 8, 19, 7, 24]
})

np.random.seed(200)
k = 5
centroids[i] = [x, y]
centroids = {
    i + 1: [np.random.randint(0, 80), np.random.randint(0, 80)]
    for i in range(k)
    }

fig = plt.figure(figsize=(5, 5))
plt.scatter(df['x'], df['y'], color='k')
colmap = {1: 'r', 2: 'g', 3: 'b'}
for i in centroids.keys():
    plt.scatter(*centroids[i], color=colmap[i])
plt.xlim(0, 80)
plt.ylim(0, 80)
plt.show()

Q3: SVM

import numpy as np
import matplotlib.pyplot as plt
from matplotlib import style
style.use("ggplot")
from sklearn import svm
x = [1, 5, 1.5, 8, 1, 9]
y = [2, 8, 1.8, 8, 0.6, 11]

plt.scatter(x,y)
plt.show()


X = np.array([[1,2],
             [5,8],
             [1.5,1.8],
             [8,8],
             [1,0.6],
             [9,11]])

y = [0,1,0,1,0,1]

clf = svm.SVC(kernel='linear', C = 1.0)
clf.fit(X,y)

print(clf.predict([0.58,0.76]))
print(clf.predict([10.58,10.76]))

w = clf.coef_[0]
print(w)

a = -w[0] / w[1]

xx = np.linspace(0,12)
yy = a * xx - clf.intercept_[0] / w[1]

h0 = plt.plot(xx, yy, 'k-', label="non weighted div")

plt.scatter(X[:, 0], X[:, 1], c = y)
plt.legend()
plt.show()

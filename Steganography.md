# Steganography

## A noob's guide to stego

> Oh no, I have a **.png** image!! What am I going to do?
> Oh no, I have a **.jpg** image!! What am I going to do?

## Tools

### OpenCV

Some basic scripts that may be useful for manipulating channels, xoring images, etc.

#### Xoring images

```python
import cv2
    .
    .
    .
    img_1 = cv2.imread(args[0])
    img_2 = cv2.imread(args[1])
    img_xor = cv2.bitwise_xor(img_1, img_2)

    cv2.imshow('XOR Image', img_xor)
    cv2.waitKey(0)
    cv2.destroyAllWindows()
```

#### Remove R channel from image

```python
import cv2
    .
    .
    .
    img = cv2.imread(args[0])
    b, g, r =  cv2.split(img)
    edited_img = cv2.merge([b, g, np.zeros_like(r)])
    cv2.imwrite("edited_image.jpg", edited_img)
```

### pillow

An example of pillow library usage can be seen in this [Writeup](https://ctftime.org/writeup/27208).

## Honorable Mentions

- [Rick GOAT](https://0xrick.github.io/lists/stego/#steganography)
Very useful and detailed information about a variety of stego tools.

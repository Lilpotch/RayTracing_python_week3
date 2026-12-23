# RT-python-week03
Ray tracing course week 03

This repository is for 'Raytracing in Entertainment Industry' (01418283).
This course is set to be taught for undergrad students at Dept of Computer Science, Faculty of Science, Kasetsart University.
The codes were rewritten and modified from https://raytracing.github.io/books/RayTracingInOneWeekend.html.

**Prerequisites :**
1. C/C++ or python.
2. Object-Oriented Programming (OOP).
3. Linear algebra for undergrad students.


**Conda Environment Setup:**
```bash
conda create -n raytracing python=3.12 -y
conda activate raytracing
conda install numpy pillow -y
pip install progressbar2
python main.py
```


**Class assignment**

1. Modify 'find_intersection()' to render a square with arbitrary size and location using different 't' and 'Interval'. Save your render result as "week03-1.png". Submit the rendered image and your modified code. 

2. Modify 'find_intersection()' to render 3 squares with various sizes and locations. Save your render result as "week03-2.png". Submit the rendered image and your modified code. Please also explain the relationship between 't' and 'Interval'.

3. Reuse the code from (2.). Replace 'get_center_ray()' with 'get_ray()'. Render the result. Save your render result as "week03-3.png". Submit the rendered image.Explain the differences between results from (2.) and (3.).

4. Generate random rays at the same pixel using 'get_ray()' and 'samples_per_pixel'. The result from 'get_color()' is then accumulated to 'pixel_color' and scaled in 'write_to_film()'. See the difference between (3.) and (4.). Save your render result as "week03-4.png". Submit the rendered image and your modified code.

5. Draw Class diagram of the codes.

**Class assignment answers:**
- [Google Doc (Answers & Explanations)](https://docs.google.com/document/d/1lNIsjjkH8EsgxgaP7UMcgL0zrU0_jsNZksAX4v6EX3k/edit?usp=sharing) 



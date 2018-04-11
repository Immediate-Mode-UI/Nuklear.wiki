!! Need documentation and example for other sort of Row? !!<br>
## Static Rows:
```cpp
            // This will create a row layout with a single collumn
            nk_layout_row_begin(ctx, NK_STATIC, 30, 1);
            {
                nk_layout_row_push(ctx, 100);
                nk_label(ctx, "First Row", NK_TEXT_LEFT);


                nk_layout_row_push(ctx, 100);
                nk_label(ctx, "Second Row", NK_TEXT_LEFT);
            }
            nk_layout_row_end(ctx);
```
## Dynamic Rows:<br>
Defining dynamic rows works similarly. Instead of NK_STATIC you need to use NK_DYNAMIC.<br>
The second argument of nk_layout_row_push has a different meaning when working with dynamic rows.
For static rows it describes an absolute width. Dynamic rows use a width percentage instead (e.g. 0.25f for 25% width).

![](http://i.imgur.com/NYj3pb8.png)
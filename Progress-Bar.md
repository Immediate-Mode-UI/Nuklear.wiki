The following parameters are needed for the progressbar

```C++
nk_size currentValue = 45;
nk_size maxValue = 100;
nk_modify modifyable = NK_MODIFYABLE;
```

`modifyable` can be `NK_FIXED` or `NK_MODIFIABLE`. If the modifier is set to `NK_MODIFIABLE` the user can change the value of the progress bar by clicking on it (like the slider)

To render the progressbar just call `nk_progress`

```C++
if( nk_progress(ctx, &currentValue, maxValue , modifyable ) )
{
    // the value of the progress bar changed, the new value is stored in currentValue
}
```

![](http://i.imgur.com/H7vlM4p.png)
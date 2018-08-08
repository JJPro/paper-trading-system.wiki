1. give input a class name : `config-panel-field`

2. add this function to your code, and trigger it with the failed input element:
```
  function _animate_error(el){
    el.classList.add("error");
    el.addEventListener("animationend", () => {
      el.classList.remove("error");
    });
  }
```

3. The CSS in app.scss will take care of the animation.

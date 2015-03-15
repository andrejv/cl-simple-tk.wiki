Functions implemented for menus:
* `(menu-add-command m label fun &rest options)`
* `(menu-add-radio m label variable value &rest options)`
* `(menu-add-checkbutton m label variable value &rest options)`
* `(menu-add-cascade m label submenu &rest options)`
* `(menu-add-separator m)`
* `(menu-activate m ind)`
* `(menu-delete m start &optional ent)`
* `(menu-entrycget m ind opt)`
* `(menu-entryconfigure m ind &rest options)`
* `(menu-index m ind)`
* `(menu-insert-command m ind label fun &rest options)`
* `(menu-insert-radio m ind label variable value &rest options)`
* `(menu-insert-checkbutton m ind label variable value &rest options)`
* `(menu-insert-cascade m ind label submenu &rest options)`
* `(menu-insert-separator m ind)`
* `(menu-invoke m ind)`
* `(menu-popup m x y)`

To disable tearoff effect set the `:tearoff` option to `nil` when creating the menu. To add the menu to a window (`toplevel` or `menubutton`) use the `window-configure` function with the `:menu` option.

Example:
```lisp
(defpackage :tk-user
  (:use :cl :tk)
  (:export :main))

(in-package :tk-user)

(defun main ()
  (with-tk-root (root)
    (setf (window-title root) "Menus")
    (setf (window-geometry root) "400x400+300+300")

    (let* ((f (labelframe :parent root :text "Menu selection:"))
           (mbar (menu :parent root))
           (file (menu :parent mbar))
           (sub (menu :parent file))
           (var (string-var)))

      (pack f :expand t :fill "both")
      
      (menu-add-command sub "One" (lambda ()
                                    (setf (var-value var) "one")))
      (menu-add-command sub "Two" (lambda ()
                                    (setf (var-value var) "two")))
      
      (menu-add-cascade file "Submenu" sub)
      (menu-add-command file "Open" (lambda ()
                                      (setf (var-value var) "open")))
      (menu-add-separator file)
      (menu-add-command file "Quit" (lambda ()
                                      (window-destroy root)))

      (menu-add-cascade mbar "File" file)

      (pack (label :textvariable var :parent f)
            :expand t)

      (bind-event f "<Button-1>"
                  (lambda (ev)
                    (let ((m (menu :parent f)))
                      (menu-add-command m "One" (lambda ()
                                                  (setf (var-value var) "one")))
                      (menu-add-command m "Two" (lambda ()
                                                  (setf (var-value var) "two")))
                      (destructuring-bind (x y)
                          (event-mouse-position ev)
                        (menu-popup m (+ (window-rootx f) x) (+ (window-rooty f) y))))))

      (window-configure root :menu mbar))))
```

[Tcl/Tk documentation for menus](http://www.tcl.tk/man/tcl8.6/TkCmd/menu.htm).
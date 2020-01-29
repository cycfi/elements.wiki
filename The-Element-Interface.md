The `element` is the class that deals with the graphic representation of fine-grained elements inside a window which may be static graphics or active controls. Elements are light-weight objects. By design, they are minimal in terms of memory footprint. For example, elements do not have information about their coordinates. That means that the client has to supply the information on where an element is drawn. That is done using `context` parameters that most of the element's member functions take. For example:

```virtual void draw(context const& ctx);```

## context

The `draw` interface above implies that you need to supply some "context" in order to draw an element. The `context` class provides information such as the element's `bounds` &#151;a rectangle that indicates where the element needs to be drawn. 

### basic_context

The `context` class inherits from the `basic_context`, a struct which contains a reference to the `view` &#151;the main content view inside a window where elements are placed, and a `canvas` &#151;a drawing surface where the elements are drawn.

```
   struct basic_context
   {
      basic_context(elements::view& view_, elements::canvas& canvas_)
       : view(view_)
       , canvas(canvas_)
      {}

      basic_context(basic_context const&) = default;
      basic_context& operator=(basic_context const&) = default;

      elements::view&        view;
      elements::canvas&      canvas;
   };
```

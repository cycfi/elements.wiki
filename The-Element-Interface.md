The `element` is the class that deals with the graphic representation of fine-grained elements inside a window which may be static graphics or active controls. Elements are light-weight objects. By design, they are minimal in terms of memory footprint. For example, elements do not have information about their coordinates. That means that the client has to supply the information on where an element is drawn. That is done using `context` parameters that most of the element's member functions take. For example:

```virtual void draw(context const& ctx);```

## context

The `draw` interface above implies that you need to supply some "context" in order to draw an element. The `context` class provides information such as the element's `bounds` &#151;a rectangle that indicates where the element needs to be drawn. 

### basic_context

The `context` class inherits from the `basic_context`, a struct which contains a reference to the `view` &#151;the main content view inside a window where elements are placed, and a `canvas` &#151;a drawing surface where the elements are drawn.

```
struct basic_context
{
   basic_context(elements::view& view_, elements::canvas& canvas_);
   basic_context(basic_context const&) = default;
   basic_context& operator=(basic_context const&) = default;

   elements::view&      view;
   elements::canvas&    canvas;
};
```
The `context` class inherits from `basic_context` and additionally includes a pointer to the "current" element being drawn, a pointer to its parent element in the elements hierarchy (that which contains it), and the element's `bounds` &#151;a rectangle that indicates where the element needs to be drawn. 

Only one `element` member function takes in a `basic_context` argument, the `limits` member function (more on that later). Other than that, all the other `element` member functions take in a `context` argument. The reason for this is that the at the point where the `limits` is called, the element's position and parent-child relationships in the elements hierarchy have not been established yet.

```
class context : public basic_context
{
public:

   context(context const& rhs, elements::rect bounds_);
   context(context const& parent_, element* element_, elements::rect bounds_);
   context(class view& view_, class canvas& canvas_, element* element_, elements::rect bounds_);
   context(context const&) = default;
   context& operator=(context const&) = default;

   /*...*/

   elements::element*   element;
   context const*       parent;
   elements::rect       bounds;
};
```

## widget factories

## widgets around other widgets

```cpp
template <std::size_t size, typename Subject>
radial_marks_element<size, Subject> radial_marks(Subject&& subject);
   
// s... can be anything accepted by std::string ctor
template <std::size_t size, typename Subject, typename... S>
radial_labels_element<size, Subject, sizeof...(S)> radial_labels(Subject&& subject, float font_size, S&&... s);
```

## layout/size control

### alignment

Align an element verically or horizontally.

```cpp
template <typename Subject>
halign_element<Subject> halign(float align, Subject&& subject);

// equivalent to halign(0.0, subject)
template <typename Subject>
halign_element<Subject> align_left(Subject&& subject);

// equivalent to halign(0.5, subject)
template <typename Subject>
halign_element<Subject> align_center(Subject&& subject);

// equivalent to halign(1.0, subject)
template <typename Subject>
halign_element<Subject> align_right(Subject&& subject);

template <typename Subject>
valign_element<Subject> valign(float align, Subject&& subject);

// equivalent to valign(0.0, subject)
template <typename Subject>
valign_element<Subject> align_top(Subject&& subject);

// equivalent to valign(0.5, subject)
template <typename Subject>
valign_element<Subject> align_middle(Subject&& subject);

// equivalent to valign(1.0, subject)
template <typename Subject>
valign_element<Subject> align_bottom(Subject&& subject);
```

extra alignment wrappers:

```cpp
auto align_left_top(Subject&& subject);
auto align_center_top(Subject&& subject);
auto align_right_top(Subject&& subject);
auto align_left_middle(Subject&& subject);
auto align_center_middle(Subject&& subject);
auto align_right_middle(Subject&& subject);
auto align_left_bottom(Subject&& subject);
auto align_center_bottom(Subject&& subject);
auto align_right_bottom(Subject&& subject);
```

### size control

```cpp
template <typename Subject>
size_element<Subject> fixed_size(point size, Subject&& subject);

template <typename Subject>
hsize_element<Subject> hsize(float width, Subject&& subject);

template <typename Subject>
vsize_element<Subject> vsize(float height, Subject&& subject);

template <typename Subject>
min_size_element<Subject> min_size(point size, Subject&& subject);

template <typename Subject>
hmin_size_element<Subject> hmin_size(float width, Subject&& subject);

template <typename Subject>
vmin_size_element<Subject> vmin_size(float height, Subject&& subject);

template <typename Subject>
vmin_size_element<Subject> vmin_size(float height, Subject&& subject);

template <typename Subject>
hstretch_element<Subject> hstretch(float stretch, Subject&& subject);

template <typename Subject>
vstretch_element<Subject> vstretch(float stretch, Subject&& subject);

template <typename Subject>
limit_element<Subject> limit(view_limits limits, Subject&& subject);

template <typename Subject>
scale_element<Subject> scale(float scale_, Subject&& subject);
```


### lifetime management

For `share()`, the element must be allocated as if by `std::make_shared`; otherwise it will throw `std::bad_weak_ptr`.

```cpp
template <typename Element>
std::shared_ptr<std::decay_t<Element>> share(Element&& e);

template <typename Element>
std::weak_ptr<Element> get(std::shared_ptr<Element> const& ptr);
```

### type management

Transform a type into a different type which offers `element` type interface.

```cpp
template <typename Element>
indirect<reference<std::remove_reference_t<Element>>> link(Element& rhs);

template <typename Element>
indirect<shared_element<Element>> hold(std::shared_ptr<Element> rhs);

indirect<shared_element<element>> hold_any(std::shared_ptr<element> rhs);
```
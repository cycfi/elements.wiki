The `view` is the class that represents the content of a window and handles events related to presentation and user interaction. This is the main class that directly deals with the operating system's graphical user interface. The `view` is cross platform. The `view` inherits from `base_view` which implements necessary platform specific code for each supported environment.

```c++
   struct context;
   class window;
   class idle_tasks;

   class view : public base_view
   {
   public:
                           view(host_view h);
                           view(window& win);
                           ~view();

      virtual void         draw(cairo_t* ctx, rect area) override;
      virtual void         click(mouse_button btn) override;
      virtual void         drag(mouse_button btn) override;
      virtual void         cursor(point p, cursor_tracking status) override;
      virtual void         scroll(point dir, point p) override;
      virtual void         key(key_info const& k) override;
      virtual void         text(text_info const& info) override;
      virtual void         focus(focus_request r) override;
      virtual void         poll() override;

      void                 layout();
      void                 layout(element &element);

      virtual void         refresh() override;
      virtual void         refresh(rect area) override;
      void                 refresh(element& element);
      void                 refresh(context const& ctx);
      rect                 dirty() const;

      struct undo_redo_task
      {
         std::function<void()> undo;
         std::function<void()> redo;
      };

      void                 add_undo(undo_redo_task t);
      bool                 has_undo();
      bool                 has_redo();
      bool                 undo();
      bool                 redo();

      using content_type = layer_composite;
      using layers_type = layer_composite::container_type;

      content_type&        content();
      content_type const&  content() const;
      void                 content(layers_type&& layers);
      void                 add(element_ptr e);
      void                 remove(element_ptr e);

      view_limits          limits() const;
      mouse_button         current_button() const;

      using change_limits_function = std::function<void(view_limits limits_)>;
      change_limits_function on_change_limits;

      using io_context = boost::asio::io_context;
      io_context&          io();

                           template <typename T, typename F>
      void                 post(T duration, F f);

                           template <typename F>
      void                 post(F f);

   private:

      layer_composite      _content;

      bool                 set_limits();

      rect                 _dirty;
      rect                 _current_bounds;
      view_limits          _current_limits = { { 0, 0 }, { full_extent, full_extent} };
      mouse_button         _current_button;
      bool                 _is_focus = false;

      using undo_stack_type = std::stack<undo_redo_task>;
      undo_stack_type      _undo_stack;
      undo_stack_type      _redo_stack;

      io_context           _io;
      io_context::work     _work;
   };
```
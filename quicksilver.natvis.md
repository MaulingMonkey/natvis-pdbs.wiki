```xml
<?xml version="1.0" encoding="utf-8"?>
<AutoVisualizer xmlns="http://schemas.microsoft.com/vstudio/debugger/natvis/2010">

  <!-- quicksilver::lifecycle -->

  <Type Name="quicksilver::lifecycle::event::Event">
    <DisplayString Condition="*((unsigned char*)(this)) ==  0">Event::Closed</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  1">Event::Focused</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  2">Event::Unfocused</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  3">Event::Key({__0,en}, {__1,en})</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  4">Event::Typed({*(char32_t*)((char*)this + 4)})</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  5">Event::MouseMoved({*(quicksilver::geom::vector::Vector*)((char*)this + 4)})</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  6">Event::MouseEntered</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  7">Event::MouseExited</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  8">Event::MouseWheel({*(quicksilver::geom::vector::Vector*)((char*)this + 4)})</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) ==  9">Event::MouseButton({*(quicksilver::input::mouse::MouseButton*)((char*)this + 1),en}, {*(quicksilver::input::button_state::ButtonState*)((char*)this + 2),en})</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) == 10">Event::GamepadAxis({*(int32_t*)((char*)this + 4)}, {*(quicksilver::input::gamepad::GamepadAxis*)((char*)this + 1),en}, {*(float*)((char*)this + 8)})</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) == 11">Event::GamepadButton({*(int32_t*)((char*)this + 4)}, {*(quicksilver::input::gamepad::GamepadButton*)((char*)this + 8),en}, {*(quicksilver::input::button_state::ButtonState*)((char*)this + 1),en})</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) == 12">Event::GamepadConnected({*(int32_t*)((char*)this + 4)})</DisplayString>
    <DisplayString Condition="*((unsigned char*)(this)) == 13">Event::GamepadDisconnected({*(int32_t*)((char*)this + 4)})</DisplayString>

    <Expand>
      <!-- Event::Key -->
      <Item Name="0" Condition="*((unsigned char*)(this)) ==  3">__0,en</Item>
      <Item Name="1" Condition="*((unsigned char*)(this)) ==  3">__1,en</Item>

      <!-- Event::Typed -->
      <Item Name="0" Condition="*((unsigned char*)(this)) ==  4">*(char32_t*)((char*)this + 4)</Item>

      <!-- Event::MouseMoved -->
      <Item Name="0" Condition="*((unsigned char*)(this)) ==  5">*(quicksilver::geom::vector::Vector*)((char*)this + 4)</Item>

      <!-- Event::MouseWheel -->
      <Item Name="0" Condition="*((unsigned char*)(this)) ==  8">*(quicksilver::geom::vector::Vector*)((char*)this + 4)</Item>

      <!-- Event::MouseButton -->
      <Item Name="0" Condition="*((unsigned char*)(this)) ==  9">*(quicksilver::input::mouse::MouseButton*)((char*)this + 1)</Item>
      <Item Name="1" Condition="*((unsigned char*)(this)) ==  9">*(quicksilver::input::button_state::ButtonState*)((char*)this + 2)</Item>

      <!-- Event::GamepadAxis -->
      <Item Name="0" Condition="*((unsigned char*)(this)) == 10">*(int32_t*)((char*)this + 4)</Item>
      <Item Name="1" Condition="*((unsigned char*)(this)) == 10">*(quicksilver::input::gamepad::GamepadAxis*)((char*)this + 1)</Item>
      <Item Name="2" Condition="*((unsigned char*)(this)) == 10">*(float*)((char*)this + 8)</Item>

      <!-- Event::GamepadButton -->
      <Item Name="0" Condition="*((unsigned char*)(this)) == 11">*(int32_t*)((char*)this + 4)</Item>
      <Item Name="1" Condition="*((unsigned char*)(this)) == 11">*(quicksilver::input::gamepad::GamepadButton*)((char*)this + 8)</Item>
      <Item Name="2" Condition="*((unsigned char*)(this)) == 11">*(quicksilver::input::button_state::ButtonState*)((char*)this + 1)</Item>

      <!-- Event::GamepadDisconnected -->
      <Item Name="0" Condition="*((unsigned char*)(this)) == 12">*(int32_t*)((char*)this + 4)</Item>

      <!-- Event::GamepadConnected -->
      <Item Name="0" Condition="*((unsigned char*)(this)) == 13">*(int32_t*)((char*)this + 4)</Item>
    </Expand>
  </Type>



  <!-- quicksilver::graphics -->

  <Type Name="alloc::rc::Rc&lt;quicksilver::backend::image_data::ImageData&gt;">
    <DisplayString>#{ptr.pointer->value.id} (size: [{ptr.pointer->value.width}x{ptr.pointer->value.height}])</DisplayString>
    <Expand>
      <Item Name="id"     >ptr.pointer->value.id</Item>
      <Item Name="width"  >ptr.pointer->value.width</Item>
      <Item Name="height" >ptr.pointer->value.height</Item>
    </Expand>
  </Type>



  <!-- quicksilver::geom -->
  <Type Name="quicksilver::geom::vector::Vector">
    <DisplayString>[{x,g},{y,g}]</DisplayString>
    <Expand>
      <Item Name="x">x,g</Item>
      <Item Name="y">y,g</Item>
    </Expand>
  </Type>

  <Type Name="quicksilver::geom::rectangle::Rectangle">
    <DisplayString>[{pos.x,g},{pos.y,g}]..[{pos.x + size.x,g},{pos.y + size.y,g}] (size: [{size.x,g},{size.y,g}])</DisplayString>
  </Type>

</AutoVisualizer>
```
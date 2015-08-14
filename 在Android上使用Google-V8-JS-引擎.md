在[cantk-runtime](https://github.com/drawapp8/cantk-runtime)中直接使用的webview，通过JAVA扩展接口把Canvas的2d Context的API定向到JNI，通过OpenGL来图形加速，渲染速度大大提高。后来测试发现在大部分手机上都很正常，但是在有的老手机上速度不稳定，出现突然卡顿的情况。经过研究发现原因是老版本的webkit里没有requestAnimationFrame这个接口(或类似接口),用setTimeout来模拟的requestAnimationFrame非常不稳定。

为了解决这个问题，我们决定像其它Runtime一样集成Google V8 JS引擎，自己模拟一个webview出来。架构也相当简单，上面用GLSurfaceView，在JNI里使用Google V8 JS引擎来JS代码，在onDrawFrame里去执行requestAnimationFrame注册的函数，经过测试性能相当稳定。

Google V8 JS引擎在缺省情况下用起来非常顺手，它自带的例子里的代码拿来就可以用，比如：
```
int main(int argc, char* argv[]) {
  v8::V8::InitializeICU();
  v8::Platform* platform = v8::platform::CreateDefaultPlatform();
  v8::V8::InitializePlatform(platform);
  v8::V8::Initialize();
  v8::V8::SetFlagsFromCommandLine(&argc, argv, true);
  ShellArrayBufferAllocator array_buffer_allocator;
  v8::V8::SetArrayBufferAllocator(&array_buffer_allocator);
  v8::Isolate* isolate = v8::Isolate::New();
  run_shell = (argc == 1);
  int result;
  {
    v8::Isolate::Scope isolate_scope(isolate);
    v8::HandleScope handle_scope(isolate);
    v8::Handle<v8::Context> context = CreateShellContext(isolate);
    if (context.IsEmpty()) {
      fprintf(stderr, "Error creating context\n");
      return 1;
    }
    v8::Context::Scope context_scope(context);
    result = RunMain(isolate, argc, argv);
    if (run_shell) RunShell(context);
  }
  v8::V8::Dispose();
  v8::V8::ShutdownPlatform();
  delete platform;
  return result;
}

```




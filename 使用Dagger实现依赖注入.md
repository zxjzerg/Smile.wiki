这篇文章的重点是在Smile项目中使用Dagger 2的配置思路，关于如何上手Dagger 2请参考文章中的**学习资料**章节。
本文编写时Dagger 2的版本号为2.10。

## Component和Module的配置
### Module配置
* ApplicationModule - 管理Application级别的对象，例如Application对象。会被ApplicationComponent引用。
* UserModule - 管理登陆相关的对象，例如用户的个人信息、配置等。
* ActivityModule - 用于管理Activity通用的对象，例如Activity对象。
* FragmentModule - 用于管理Fragment通用的对象，例如Fragment对象。
* xxxActivityModule - 管理某个具体的Activity用到的对象，例如具体View、Presenter等。
* xxxFragmentModule - 管理某个具体的Fragment用到的对象，例如具体View、Presenter等。

### Component配置
1. ApplicationComponent - 与应用的生命周期相同的Component，在`Application.onCreate()`中初始化。
2. UserComponent - 与登录用户的生命周期相同的Component，当用户登录成功时初始化，当用户登出时销毁。这里有一个需要注意的场景，就是用户已经登录但是Application对象被重新创建时，需要恢复UserComponent。
3. xxxActivityComponent - 每个使用Dagger 2的Activity都会有一个与之对应的xxxActivityComponent（例如LoginActivityComponent、UserActivityComponent），用于配置其使用到的依赖。会配置为ApplicationComponent或者UserComponent的SubComponent，依据该Activity是否在用户登录后才可见来区分。
4. xxxFragmentComponent - 每个使用Dagger 2的Fragment都会有一个与之对应的xxxFragmentComponent（例如MomentListFragmentComponent、SettingsFragmentComponent），用于配置其使用到的依赖。会配置为其容器Activity中Component的SubComponent。

### Dagger相关的抽象类
#### DaggerApplication
```java
public class DaggerApplication extends Application {

  private ApplicationComponent applicationComponent;
  private UserComponent userComponent;

  @Override
  public void onCreate() {
    super.onCreate();
    initInjector();
  }

  private void initInjector() {
    applicationComponent = DaggerApplicationComponent.builder().applicationModule(new ApplicationModule(this)).build();
  }

  public ApplicationComponent getApplicationComponent() {
    return applicationComponent;
  }

  /**
   * Get instance of {@link UserComponent}.
   * <br/>When null, will check if the user has login before and try to restore the component.
   */
  public UserComponent getUserComponent() {
    if (userComponent == null) {
      restoreUserComponent();
    }
    return userComponent;
  }

  private void restoreUserComponent() {
    if (getSharedPreferences("auth", MODE_PRIVATE).getBoolean("auto_login", false)) {
      userComponent = applicationComponent.getUserComponent();
    }
  }

  public void initUserComponent() {
    userComponent = applicationComponent.getUserComponent();
    getSharedPreferences("auth", MODE_PRIVATE).edit().putBoolean("auto_login", true).apply();
  }

  public void releaseUserComponent() {
    userComponent = null;
    getSharedPreferences("auth", MODE_PRIVATE).edit().putBoolean("auto_login", false).apply();
  }
}
```

在`getUserComponent()`中检查了是否需要恢复UserComponent，因为会出现用户已经登陆，但是Application被重启之后UserComponent没有初始化的情况。

#### DaggerActivity
```java
// 添加了Dagger 2相关生命周期方法的Activity基类
public abstract class DaggerActivity extends BaseActivity {

  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    initDaggerComponent();
  }

  /** Implement this method to initialize your Component for this Activity. */
  protected abstract void initDaggerComponent();

  /** Implement this method to release your Component for this Activity.
   * <br/>This method can be left empty if there are no specified instances should be released manually */
  protected abstract void releaseDaggerComponent();

  protected ApplicationComponent getApplicationComponent() {
    return getDaggerApplication().getApplicationComponent();
  }

  @Nullable
  protected UserComponent getUserComponent() {
    return getDaggerApplication().getUserComponent();
  }

  public DaggerApplication getDaggerApplication() {
    if (getApplication() instanceof DaggerApplication) {
      return (DaggerApplication) getApplication();
    } else {
      throw new IllegalAccessError("Project's Application not extends DaggerApplication!");
    }
  }
}
```

#### DaggerActivity
```java
// 添加了Dagger 2相关生命周期方法的Fragment基类
public abstract class DaggerFragment extends BaseFragment {

  protected boolean componentCreated = false;

  @Override
  public void onActivityCreated(Bundle savedInstanceState) {
    super.onActivityCreated(savedInstanceState);
    if (!componentCreated) {
      initDaggerComponent();
      componentCreated = true;
    }
    onDependencyCreated();
  }

  @Override
  public void onDestroy() {
    releaseDaggerComponent();
    componentCreated = false;
    super.onDestroy();
  }

  /** Called after view is created and all dependencies is ready.
   * <br/>Share same lifecycle with onActivityCreated(). */
  protected void onDependencyCreated() {}

  /** Implement this method to initialize your Component for this Fragment. */
  protected abstract void initDaggerComponent();

  /** Implement this method to release your Component for this Fragment.
   * <br/>This method can be left empty if there are no specified instances should be released manually */
  protected abstract void releaseDaggerComponent();

  protected DaggerApplication getDaggerApplication() {
    return getDaggerActivity().getDaggerApplication();
  }

  protected DaggerActivity getDaggerActivity() {
    if (getActivity() == null) {
      throw new IllegalStateException("Cannot get Activity!");
    }

    if (getActivity() instanceof DaggerActivity) {
      return (DaggerActivity) getActivity();
    } else {
      throw new IllegalAccessError("This fragment not contained in DaggerActivity!");
    }
  }
}
```

* `onDependencyCreated()` 新增的生命周期方法，当`super.onActivityCreated()`执行完成并且Component初始化完成之后被执行。这个方法调用时，View都是新创建的，Component是初始化完成的。所以一些View相关并且依赖于Component的方法需要写在这个方法中。
* 在`onActivityCreated()`而不是`onCreate()`中初始化Component，是因为Fragment的Component一般会依赖于它容器Activity的Component，只有当`onActivityCreated`调用时才能确保Activity和它的Component已经被创建。
* 用`componentCreated`记录Component是否已经创建，由于`onActivityCreated()`会比`onCreate()`调用的更加频繁且和`onDestroy()`调用频率不对应，可以参考Fragment的生命周期。为了不反复创建Component，于是增加了`componentCreated`变量来标识Component是否被创建过。

一个继承了`DaggerFragment`的例子

```java
public class MomentListFragment extends DaggerFragment implements MomentListContract.View {

  @Inject MomentListContract.Presenter presenter;
  private MomentListFragmentComponent momentListFragmentComponent;

  @Override
  protected void initDaggerComponent() {
    if (getActivity() instanceof MainActivity) {
      momentListFragmentComponent = ((MainActivity) getActivity()).getComponent()
        .getMomentsFragmentComponent(new FragmentModule(this), new MomentListFragmentModule(this));
      momentListFragmentComponent.inject(this);
    }
  }

  @Override
  protected void releaseDaggerComponent() {
    momentListFragmentComponent = null;
  }

  @Override
  protected void onDependencyCreated() {
    presenter.create();
  }
}
```
`presenter.create()` 方法中实现调用后台数据接口，并将数据显示到界面上。将这个方法放在`onDependencyCreated()`而不是`onCreate()`中的是因为，`presenter`是注入进来的，所以调用时Component必须已经初始化完成。而不放在`initDaggerComponent()`中的原因是，`initDaggerComponent()`与`onCreateView()`的生命周期不同步，所以会出现View被重新创建了，但是`initDaggerComponent()`不被调用的情况，而`onDependencyCreated()`在每次`onCreateView()`之后都会被调用。

## 学习资料
### 文档
* [Dependency Injection with Dagger 2](https://github.com/codepath/android_guides/wiki/Dependency-Injection-with-Dagger-2) - codepath上的Dagger 2的学习文档，看完之后可以有个系统的理解
* [Snorkeling with Dagger 2](http://konmik.com/post/snorkeling_with_dagger_2/) - 同样也是一篇较为完整Dagger 2的学习文档
* [GithubClient](https://github.com/frogermcs/GithubClient) - 一个较复杂的使用例子源码加上ReadMe中的blog
* [官方Guide文档](https://google.github.io/dagger/users-guide.html) - 一开始看估计看不明白，所以只需要看个大概，之后遇到具体问题的时候需要常回到这里看看，能在这里看到所有API的用法

### 视频
* [The Future of Dependency Injection with Dagger 2](https://www.youtube.com/watch?v=plK0zyRLIP8) - Jake Wharton的演讲
* [DAGGER 2 - A New Type of dependency injection](https://www.youtube.com/watch?v=oK_XtfXPkqw) - Dagger 2的开发人员演讲

最终想掌握Dagger的用法，还是需要亲手实践，尝试在项目中去使用它，才可以达到真正的理解。我在学习Dagger的过程中是通过边写边看文档边重构的做法来进行学习，在一次次的重构中不断加深理解。


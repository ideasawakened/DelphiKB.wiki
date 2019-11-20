Parent: [[Home]]

* Two distinct platforms for GUI applications:
  * VCL: Legacy framework for Win32/Win64 applications
  * FMX: Cross-platform support
* Native compilers for cross platform development
  * See [[Delphi Supported Operating Systems]]
* TMultiView (FMX)
  * `2015-09-09` **Blog Post** by Sarina DuPont [New Windows 10 TMultiView Mode](https://community.idera.com/developer-tools/b/blog/posts/using-the-new-windows-10-tmultiview-mode-in-your-firemonkey-applications)
* TSplitView (VCL)
  * `2016-05-09` **YouTube Video** by Embarcadero [Show and Hide Transient Content in Your VCL UI Using TSplitView and C++Builder](https://youtu.be/3hUG8o7PpCU)
  * `2015-09-02` **Blog Post** by Sarina DuPost [New Windows 10 VCL UI Controls](https://community.idera.com/developer-tools/b/blog/posts/getting-started-with-the-new-windows-10-vcl-ui-controls-in-rad-studio-10-seattle)
* TTaskbar component: _Avoid_
  * https://stackoverflow.com/questions/31698788/ttaskbar-incompatibility
  * https://stackoverflow.com/questions/34427903/what-is-the-proper-way-to-create-ttaskbar-instance-at-runtime
  * https://community.idera.com/developer-tools/programming-languages/f/delphi-language/70556/ttaskbar-throws-etaskbarexception-could-not-register-tab/90788#90788
  * Possible alternative: https://github.com/chaosben/theunknownones/wiki/TaskbarListComponents
* Inline variable definitions - as of 10.3 Rio
  * `2018-11-02` **grijjy.com blog post** [Inline variables can increase performance](https://blog.grijjy.com/2018/11/02/inline-variables-can-increase-performance/)
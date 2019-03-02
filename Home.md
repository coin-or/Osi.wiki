
 _Note that these project web pages are based on Wiki, which allows users to modify the content to correct typos, add information, or share their experience and tips with other users.  You are welcome to contribute to these project web pages.  To edit these pages or submit a ticket you must first [register and login](http://www.coin-or.org/usingTrac.html)._


## Introduction

Osi (*O*pen *S*olver *I*nterface) provides an abstract base class to a generic linear programming (LP) solver, along with derived classes for specific solvers.  Many applications may be able to use the Osi to insulate themselves from a specific LP solver.  The following is a list of derived Osi classes:
|Solver|Derived Class|
|------|-------------|
|[Cbc](http://projects.coin-or.org/Cbc/wiki)|OsiCbc (unmaintained)| 
|[Clp](http://projects.coin-or.org/Clp/wiki)|OsiClp| 
|[CPLEX](http://www-01.ibm.com/software/integration/optimization/cplex)|OsiCpx|
|[DyLP](http://projects.coin-or.org/DyLP/wiki)|OsiDylp|
|[GLPK](http://www.gnu.org/software/glpk/glpk.html)|OsiGlpk|
|[Gurobi](http://www.gurobi.com)|OsiGrb|
|[MOSEK](http://www.mosek.com)|OsiMsk|
|[SoPlex](http://soplex.zib.de)|OsiSpx|
|[SYMPHONY](http://projects.coin-or.org/SYMPHONY/wiki)|OsiSym|
|[Vol](http://projects.coin-or.org/Vol/wiki)|OsiVol| 
|[XPRESS-MP](http://www.fico.com/en/Products/DMTools/Pages/FICO-Xpress-Optimization-Suite.aspx)|OsiXpr|

-------------


## !Background/Download


Osi is written in C++ and is released as open source code under the [Eclipse Public License (EPL)](http://www.opensource.org/licenses/eclipse-1.0).  It is available from the [COIN-OR initiative](http://www.coin-or.org/).

The newest Osi stable version is ![](htdocs:Osi-latest-stable.png). The current release is ![](htdocs:Osi-latest-release.png).

You can obtain the Osi source code either via subversion or as a tarball. Tarballs are obtained from the [tarball directory](http://www.coin-or.org/download/source/Osi). You'll see files with names of the form `Osi_X.Y.Z.tgz`, where `X.Y.Z` specifies a point release number (_e.g._, 0.96.1). Download the tarball with the highest release number unless you have a specific reason to select an earlier release. Unpack the tarball and follow the installation instructions. Tarballs are convenient if you do not intend to do code development and are not interested in using subversion.

The recommended method to download Osi is to use subversion because it makes it easier to obtain updates. The following commands may be used to obtain and build Osi from the source code using subversion:
 1. `svn co https://projects.coin-or.org/svn/Osi/stable/0.106 coin-Osi`
 2. `cd coin-Osi`
 3. `./configure -C`
 4. `make`
 5. `make test`
 6. `make install`

Step 1 issues the subversion command to obtain the source code.  If prompted, use anonymous as the user id and your email address as the password. 

Step 3 runs a configure script that customises the package for your environment. Among other things, it generates a header file with configuration settings and creates Makefiles customised for your environment.

Step 4 builds the Osi library and executable program.

Step 5 builds and runs the Osi unit test program.

Step 6 Installs libraries, executables and header files in directories coin-Osi/lib, coin-Osi/bin and coin-Osi/include.

The [BuildTools](http://projects.coin-or.org/BuildTools/wiki) project has additional details on downloading, building, and installing.

----------


## Included Projects

If you download the Osi package, you get [these](https://projects.coin-or.org/Osi/browser/stable/0.106/Dependencies?format=raw) additional projects.

----------


## Dynamically loading commercial solver libraries


### At build time

It is possible to create an osi build that supports cplex, gurobi and xpress even if you don't have (yet) any of these solvers on your machine using [lazylpsolverlibs](https://code.google.com/p/lazylpsolverlibs/). To do so, follow these steps:

 1. Install lazylpsolverlibs (follow the instructions of the [lazylpsolverlibs wiki](https://code.google.com/p/lazylpsolverlibs/wiki/HowToSetup))
 2. Use the following command line to configure Osi:
```
./configure --with-cplex-incdir="$(pkg-config --variable=includedir lazycplex)/lazylpsolverlibs/ilcplex" \
            --with-cplex-lib="$(pkg-config --libs lazycplex)" \
            --with-gurobi-incdir="$(pkg-config --variable=includedir lazygurobi)/lazylpsolverlibs" \
            --with-gurobi-lib="$(pkg-config --libs lazygurobi)" \
            --with-xpress-incdir="$(pkg-config --variable=includedir lazyxprs)/lazylpsolverlibs" \
            --with-xpress-lib="$(pkg-config --libs lazyxprs)"
```
 3. Then follow the normal installation process (make, make install)


### At run time

Your build should now support cplex, gurobi and xpress, which means that if you install one of these solvers, osi will be able to use it. At run time, you just need to point one of the environment variables LAZYLPSOLVERLIBS_GUROBI_LIB, LAZYLPSOLVERLIBS_CPLEX_LIB or LAZYLPSOLVERLIBS_XPRS_LIB to the full path of the corresponding solver library. For example:
{{{ 
export LAZYLPSOLVERLIBS_CPLEX_LIB=/usr/ilog/cplex121/bin/x86_debian4.0_4.1/libcplex121.so
}}}


### Troubleshooting

If pkg-config reports errors during the configure step, try modifying the PKG_CONFIG_PATH variable. Most likely, you need to do:
```
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
```


---------


## Documentation

[FAQ (Frequently Asked Questions)](./FAQ)



### `Doxygen` Documentation

If you have `Doxygen` available, you can build the html documentation by typing

 `make doxydoc` 

in the directory
`coin-Osi`. Then open the file `coin-Osi/doxydoc/html/index.html` with a browser.
Note that this creates the documentation for the `Osi` 
package. If you
prefer to generate the documentation only for a subset 
of these projects, you can edit the file `coin-Osi/doxydoc/doxygen.conf` to exclude directories 
(using the `EXCLUDE` variable, for example).

If `Doxygen` is not available, you can download the documentation tarball from the
[tarball directory](http://www.coin-or.org/download/source/Osi) or use [this link](http://www.coin-or.org/Doxygen/Osi).

-------------


## !Presentations/Tutorials
 * The most recent tutorial on OSI can be accessed from the [page on presentations from the 2004 CORS/INFORMS Joint Meeting in Banff](http://www.coin-or.org/Presentations/CORSINFORMSWorkshop04/index.html).
 * [The COIN-OR Open Solver Interface: Technology Overview](http://www.coin-or.org/Presentations/CORS2004-OSI.pdf): An overview of the COIN-OR OSI and design issues for a next-generation version given at CORS/INFORMS 2004 by Matthew Saltzman.
 * [Tutorials](http://coral.ie.lehigh.edu/%7Ecoin/) page at the Lehigh Industrial and Systems Engineering Department. 


-------------


## Project Links

 * [COIN-OR Initiative](http://www.coin-or.org/)
 * [mailing list](http://list.coin-or.org/mailman/listinfo/osi)
 * [Report a bug](http://projects.coin-or.org/Osi/newticket)
 * [Osi html documentation](http://www.coin-or.org/Doxygen/Osi/hierarchy.html)
 * [OSI2 Discussion](./osi2)
 * [wiki:SuccessStories], outdated [wiki:FAQ]


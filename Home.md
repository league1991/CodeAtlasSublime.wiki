CodeAtlas is a plugin of SublimeText, which allows one to explore the call graph conveniently. The plugin uses the code analysis tool Understand (https://scitools.com) to perform symbol/reference query task.

Following (but not limited) languagues are supported: Python,C/C++,Java. 

# Interface
![interface](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415010051066-465162698.png)

# Features

1) Find callers/callees of a function.

All key shortcuts below can be used in both Sublime Text and the visualization window.

Press Alt+G to show the function/variable/class under the cursor in CodeAtlas.

Press Alt+V to show callees of current function.

Press Alt+C to show callers of current function.

![findCallerCallee](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415010116504-1778915963.gif)
Each function is represented as a green disc in the atlas. Size of the disc indicates lines of the function. The fan shape on the left of the disc indicates number of callers, and the one on the right indicates number of callees. In the figure below, there are much more callers of the function "isinstance" then that of "selectOneItem". The fan shape can warn you not to show too much callers/callees, which will totally change the figure.
The numbers on the gray lines indicate call order.

![fan](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415010118535-529466807.png)

2) Find Members of a class.
Press Alt+M the find members of a class.

![member](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415010121457-2132924736.gif)

Each member variable is represented as a pink disc in the atlas.

![var](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415010123160-1903563616.png)

Each class is represented as a blue disc. Also, Size of the disc indicates lines of the class.

![class](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415010123410-149253013.png)

3) Find references of a variable/function. 
Press Alt+U the find all references.

![ref](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415010123973-1857652329.gif)

4) Explore call graph.
Press Alt + ↑/↓/←/→ to explore through the graph.
You can select a nearby node(function/class/variable) or edge(function call/variable definition/function definitio) by pressing Alt + ↑/↓/←/→. The most likely node/edge will be selected and Sublime Editor will jump to corresponding code.
![explore](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011621613-684094086.gif)
5) Delete an unused function/class/variable
Press Alt+Delete to delete current selected function/class/variable.
![delete](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011630098-1177186366.gif)
6) Find all call paths between two nodes.
In the visualization window, using mouse middle button to drag function A to B, then all call paths from function A to B will be shown.
![callpath](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011632613-1746787122.gif)
7) Use mouse to select/drag/zoom in the visualization window directly.
![mouse](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011638488-1273027200.gif)

# Setup

1. Install Understand (home page https://scitools.com)
2. Install Sublime Text (home page http://www.sublimetext.com/)
3. In Sublime Text, press Preferences->Browse Packages go to package folder.
![package](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011641207-477992309.png)
4. Unzip and place the plugin in the package folder.
![unzip](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011641504-2017275815.png)
5. Replace Packages/CodeAtlas/CodeViewPy/understand.pyd with the one in the Understand folder(usually in SciTools/bin/pc-win32/python/understand.pyd)
![replace](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011641879-1806145305.png)
6. Open Understand and create a database for your project.
![understand](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011642270-970671067.png)
7. After finish the new project wizard, a database file will be generated.
![generate](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011651535-2097401065.png)
8. Close Understand and restart Sublime Text, then press "Start Atlas" in the context menu. Then the visualization window will be shown.
![startAtlas](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011651926-466838684.png)
9. Press Open DB in the visualization window, then find the *.udb file generated before.
![openDB](http://images2015.cnblogs.com/blog/511610/201604/511610-20160415011652254-1537050382.png)
10. Now you can use the key shortcuts above to explore the code!
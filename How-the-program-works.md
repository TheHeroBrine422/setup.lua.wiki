First, it goes through a function called Select() 

The code is

    function Select()
      clear()
      ConfigGet()
      io.write("Code Language: ")
      CL = io.read()
      if CL == "Lua" then
        io.write("Code File Name: ")
        codeDir = startCodeDirLua..io.read()..".lua"
        LuaSelect()
      else
        if CL == "HTML" then
          io.write("Code File Name: ")
          codeDir = startCodeDirHTML..io.read()..".html"
          HTMLSU()
        else
          if CL == "Java" then
            io.write("Code Project Name: ")
            codeDir = startCodeDirJava..io.read().."/"
            dir = "mkdir "..codeDir
            os.execute(dir)
            io.write("Code Class Name: ")
            JClass = io.read()
            JClassFile = codeDir..JClass..".java"
            io.write("Do you want to add any imports (yes/no)? ")
            imports = io.read()
            importsfun()
          else
            if CL == "ShellScript" then
              io.write("Code File Name: ")
              codeDir = startCodeDirShellScript..io.read()..".sh"
              SHSU()
            else
              if CL == "Love" then
                  io.write("Code Project Name: ")
                  codeDir = startCodeDirLove..io.read().."/"
                  dir = "mkdir "..codeDir
                  os.execute(dir)
                  LoveSelect()
              else
                if CL == "Exit" then
                else
                  print()
                  print("Invalid Language")
                  sleep(1)
                  Select()
                end
              end
            end
          end
        end
      end
    end


Secondly, it goes through either a secondary function to select configuration things with the code or goes straight to a [code language]SU function
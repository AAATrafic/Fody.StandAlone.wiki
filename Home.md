Welcome to the Fody.StandAlone wiki!

You can use Fody.StandAlone in a post build event to weave thirdparty assembly as shown in the ThirdPartyWrapper.sln sample.

Installing Fody.StandAlone NuGet package will download Fody.StandAlone.exe in the tools package folder(E.g : packages\Fody.StandAlone.X.Y.Z\tools).

Postbuild event sample : 
"$(SolutionDir)packages\Fody.StandAlone.1.0.2.0\tools\Fody.StandAlone.exe" -f "$(ProjectDir)FodyWeavers.xml" -t "$(TargetDir)AssemblyToInstrument.dll" -r "C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5.2\System.dll"
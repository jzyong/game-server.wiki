针对此项目封装的maven插件，主要功能：<br>
* svn更新项目代码
`<plugin><br>
	<groupId>com.jzy.game</groupId><br>
		<artifactId>game-maven-plugin</artifactId><br>
		<version>releases</version><br>
		<executions><br>
			<execution><br>
				<id>updateProject</id><br>
				<phase>clean</phase><br>
				<goals><br>
				     <goal>updateProject</goal><br>
				</goals><br>
			</execution><br>
		</executions><br>
</plugin>`		



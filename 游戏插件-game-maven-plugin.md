针对此项目封装的maven插件，主要功能：<br>
* svn更新项目代码
`					<plugin>
						<groupId>com.jzy.game</groupId>
						<artifactId>game-maven-plugin</artifactId>
						<version>releases</version>
						<executions>
							<execution>
								更新项目代码
								<id>updateProject</id>
								<phase>clean</phase>
								<goals>
									<goal>updateProject</goal>
								</goals>
							</execution>
						</executions>
					</plugin>`



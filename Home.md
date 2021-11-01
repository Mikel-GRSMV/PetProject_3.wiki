Добавлю в свой проект: JDBC Template, ORM.

Будем работать пока только с одним Servlet'ом - SignUpServlet->только его и добавлю.

Я испльзовал Spring jdbc, он позволил сделать код изящнее, благодаря DriverManagerDataSource.Но у Spring jdbc есть
еще класс jdbc template.
JDBC Template - при написании серьезной системы, он дает полный контроль над SQL-запросами.Он удобнее чем чистый jdbc
со своими statement и тд.
!!!В Spring Jdbc мы не проверяем исключения(он сам проверяет) в отличие от JDBC.!!

Начнем:
-Создадим таблицу с User'ми:
CREATE TABLE our_user (
    id SERIAL PRIMARY KEY,
    first_name VARCHAR(30),
    last_name VARCHAR(30)
);
-добавим пользователя:
INSERT INTO our_user(first_name, last_name)
VALUES ('Mike', 'Broke')
Создадим таблицу с машинами наших user'ов:
CREATE TABLE user_car(
    id SERIAL PRIMARY KEY,
    model VARCHAR(30),
    owner_id INTEGER REFERENCES our_user(id)
);
owner_id - внешний ключ.Так мы устоновлили соотношение строк между таблиц. внешний ключ ссылается на колонку
id в другой таблице.
добавим машины нашем пользователям:
INSERT INTO user_car(model, owner_id)
VALUES ('Camary', 1); //id 1 присаоили машину


- изменим наш UsersDao:
-от Spring jdbc получаем класс JdbcTemplate(Jdbc Шаблон).В новом классе dao UsersDaoJdbcTemplateImpl.
-JdbcTemplate шаблонный в нем много шаблонного кода(это тоже прослойка между чистым jdbc и БЛ)
-наш конструктор теперь выглядит так:
     private JdbcTemplate jdbcTemplate;
     public UsersDaoJdbcTemplateImpl(DataSource dataSource) {//тоже принимает DataSource
        this.jdbcTemplate = new JdbcTemplate(dataSource);
    }
-так выглядил раньше:
     private Connection connection;
     public UsersDaoImpl(DataSource dataSource) {
        try {
            this.connection = dataSource.getConnection();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
-изменеим наш метод findAll:
до изменения:
@Override
    public List<User> findAll() {
        try {
            List<User> users = new ArrayList<>();
            Statement statement = connection.createStatement();
            ResultSet resultSet = statement.executeQuery(SQL_SELECT_ALL);
            while (resultSet.next()) {
                Integer id = resultSet.getInt("id");
                String firstName = resultSet.getString("first_name");
                String lastName = resultSet.getString("last_name");

                User user = new User(id, firstName, lastName);

                users.add(user);
            }
            return users;
        } catch (SQLException e) {
            throw new IllegalStateException(e);
        }
    }
после изменения:
@Override
    public List<User> findAll() {
        return template.query(SQL_SELECT_ALL, userRowMapper);
    }
-метод query() - public <T> List<T> query(String sql, RowMapper<T> rowMapper) throws DataAccessException{}
в качестве аргумента мы передаем в него SQL-запрос, в качестве второго аргумента передаем функциональный интерфейс
RowMapper<T>.
RowMapper<>-функциональный интерфейс, используется для обработки строк ResultSet(для каждой строки).Его абстрактный метод:
T mapRow(ResultSet rs, int rowNum) throws SQLException;
-опишем правило по которому строка resultSet'а просто преобразуется в объект:
private RowMapper<User> userRowMapper = (rs, rowNum) -> {
      return new User(
                rs.getInt("id"),
                rs.getString("first_name"),
                rs.getString("last_name"));
    };

-Создав новый класс у нас меняется диаграмма, у нас на выбор два класса,мы можем пользоваться двумя. В этом вся суть
Enterprise разработки-мы делаем систему максимально гибкой.Таким образом наш сервлет зависит не от конкретной реализации
а от интерфейса(мы просто меняем интерфейсы).Мы просто меняем класс в SignUpServlet.
-RowMapper<T> избавляет нас от дублирования кода. Мы можем его переиспользовать.

!!!Теперь вопрос как отобразить реалиционное отображение наших Car и User'ов в ООП представлении?!!!
-в модели User мы создаем список машин: List<Car> cars;.
-в модели Car мы создаем пользователя:  User owner;.
Это и будет ООП отображение.

-Теперь допустим я хочу вытащить пользователя и все его машины:
напишем новый запрос к БД:
private final String SQL_SELECT_USER_WITH_CAR =
            "SELECT our_user.*, user_car.id as id, user_car.model FROM our_user LEFT JOIN user_car ON our_user.id = user_car.owner_id WHERE our_user.id = ?";
Мы знаем что все строки будут дублироваться: сделаем примитивную Map'у private Map<Integer, User> usersMap = new HashMap<>();



ВСЕ РАБОТАЕТ.


ORM
- Object RelationMapping - отображение ООП и реалиционного соотношения между собой.Автоматически мы должны уметь переводить
из реалиционной алгебры в ООП и наоборот.ВЫШЕ ЭТО ДЕЛАЕТСЯ РУКАМИ.А пока посмотрим на фреймворк, который
делает это за нас.
-этот фреймворк называется hibernate - умеет делать автоматическое отображение одно в другое.
-добавим его зависимость hibernate-ORM(hibernate-core).
-Научимся его запускать, что ему нужно при настройках-configuration:
dialect/driver-class/url/username/password.
-создаем объект Configuration.
-в папке resource создаю файл User.hbm.xml(hbm-hibernate mapping).
-в этом файле мы указываем hibernate как нужно отображать одно в другое. Если мы сделаем там поле и в нашей модели User:
к примеру поле age. то оно добавится в БД. Но для этого подключим еще одно свойство:
configuration.setProperty("hibernate.hbm2ddl.auto", "update");
-в xml generator=identity (если пшем SERIAL)
-hibernate за нас может добавлять колонки в БД.

-теперь научимся доставать данные из hibernate файла.
!в hibernate все идет в рамках сессии!
-не надо писать никаких ResultSet'ов.Обходимся сессиями.И выводим из БД элементы.
-можем так же добавлять.
-hibernate за нас генерирует SQL-запросы.

@Entity - отмечаются классы, которые представляют собой сущности базы данных. Например, если в базе данных есть таблица
User, которая содержит список пользователей, в Java должен существовать класс User, отмеченный аннотацией @Entity,
объектом этого класса будет строка таблицы User. Часто используется совместно с аннотацией @Table, которая помогает
явно определить некоторую информацию о таблице.
@Id
@GeneratedValue(Strategy = GenerationType.Identity)
@ManyToOne //много машин у удного пользователя.
@JoinColumn(name="owner_id")
-эти аннотации позволяют заменить hbm файлы
то что мы делали черезт HashMap - hibernate может это все сам.

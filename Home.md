Welcome to the hellotalk wiki!
Help me refactor the below code as per the new Spring boot 3.2.1 jdbc client. You can follow this tutorial as a basis for their new api.

https://www.sivalabs.in/spring-boot-jdbcclient-tutorial/

@Slf4j
@Component
@RequiredArgsConstructor
public class DBClient {

    private final NamedParameterJdbcTemplate jdbcTemplate;

    public NotificationEntity getNotificationItemWithStatus(UUID notificationId) {
        String sql = """
                SELECT n.*, s.id AS status_id, s.created AS status_created, s.investigation_status,
                s.investigation_assessment, s.fi_flagged_status, s.user_comment, s.version,
                (n.pan_risk_score - COALESCE(n.previous_pan_risk_score, n.pan_risk_score)) AS risk_delta
                FROM notifications n
                LEFT JOIN notifications_status s ON n.id = s.notification_id
                WHERE n.id = :notificationId
                ORDER BY s.version DESC
                LIMIT 1
                """;
        MapSqlParameterSource params = new MapSqlParameterSource();
        params.addValue("notificationId", notificationId);
        return jdbcTemplate.queryForObject(sql, params, new NotificationRowMapperWithStatus());
    }
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Изпращане...</title>
  <script>
    // увеличава брояча
    fetch("https://api.countapi.xyz/hit/signal-bobovdol/mailto-click");

    // пренасочване към mailto
    setTimeout(function() {
      window.location.href = "mailto:edno_gishe@moew.government.bg?cc=kmet@bobovdol.egov.bg,kmet_golemo_selo@bobovdol.egov.bg&subject=Сигнал%20за%20замърсяване%20на%20въздуха&body=Уважаеми%20госпожи%20и%20господа,%0A%0AС%20настоящото%20подавам%20сигнал...";
    }, 500);
  </script>
</head>
<body>
  <p>Отваря се имейлът...</p>
</body>
</html>

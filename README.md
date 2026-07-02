# Shoowey
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- Creación de la ventana principal con la paleta de colores personalizada
local Window = Rayfield:CreateWindow({
   Name = "Showey",
   LoadingTitle = "Cargando Showey Hub...",
   LoadingSubtitle = "Inspiración MX & GT",
   ConfigurationSaving = {
      Enabled = false,
      FolderName = "ShoweyHub"
   },
   Discord = {
      Enabled = false,
      Invite = "",
      Key = ""
   },
   KeySystem = false -- Cambiar a true si deseas añadir un sistema de llaves
})

-- Personalización estética (Fondo oscuro, acentos Verde, Blanco, Rojo y Azul Celeste)
-- Nota: Rayfield maneja su propio tema moderno, pero puedes ajustar los colores del sistema visual si tu ejecutor lo permite.

-- Pestaña principal: Jugadores
local PlayersTab = Window:CreateTab("Jugadores", 4483362458) -- Icono de ID de Roblox para usuarios

-- Sección de Búsqueda y Lista
local Section = PlayersTab:CreateSection("Lista de Jugadores en el Servidor")

-- Función para obtener la lista actualizada de nombres de jugadores
local function getPlayerNames()
    local names = {}
    for _, player in ipairs(game:GetService("Players"):GetPlayers()) do
        table.insert(names, player.Name)
    end
    return names
end

-- Buscador y Selector de Jugadores (Incluye barra de búsqueda automática por Rayfield)
local PlayerDropdown = PlayersTab:CreateDropdown({
   Name = "Buscar / Seleccionar Jugador",
   Options = getPlayerNames(),
   CurrentOption = {""},
   MultipleOptions = false,
   Flag = "SelectedPlayer", 
   Callback = function(Option)
       local targetName = Option[1]
       if targetName and targetName ~= "" then
           Rayfield:Notify({
              Title = "Jugador Seleccionado",
              Content = "Has seleccionado a: " .. targetName,
              Duration = 3,
              Image = 4483362458,
           })
           -- Aquí puedes añadir funciones para aplicar al jugador seleccionado (Teleport, Spectate, etc.)
       end
   end,
})

-- Botón para refrescar la lista de jugadores manualmente si entran o salen del servidor
local RefreshButton = PlayersTab:CreateButton({
   Name = "🔄 Actualizar Lista de Jugadores",
   Callback = function()
       PlayerDropdown:Refresh(getPlayerNames(), true)
       Rayfield:Notify({
          Title = "Lista Actualizada",
          Content = "Se ha refrescado la lista de jugadores correctamente.",
          Duration = 2,
          Image = 4483362458,
       })
   end,
})

---
--- DETALLES VISUALES DE LA PALETA (Opcional: Elementos decorativos de color)
---
local ColorsSection = PlayersTab:CreateSection("Sección de Estado (Temática Estética)")

local Paragraph = PlayersTab:CreateParagraph({
    Title = "🟢 Viva México | 🇬🇹 Guatemala Bella", 
    Content = "Diseño optimizado en fondo oscuro con acentos combinados:\n• Verde, Blanco y Rojo (México)\n• Azul Celeste y Blanco (Guatemala)"
})

-- Notificación inicial de éxito
Rayfield:Notify({
   Title = "Showey cargado con éxito",
   Content = "Interfaz lista para usar.",
   Duration = 5,
   Image = 4483362458,
})
